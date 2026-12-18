# CHANGELOG.md
项目：ClassFlow 系统优化｜学号：2503408033｜姓名：何梓萱

> 基线：教师仓库 `DSDH-ar/ISAD` 发放的 ClassFlow 原型（classflow.js / classflow-cloud.js 与基线 md5 一致）。
> 本次交付在**教师完整教材源码**之上做增量优化，保留教材全部页面与 v1.0 五类功能。

## v1.2 版本迭代（A1/A3 + 本地化 + 数字教材嵌入 + 局域网）

### 一、修复的关键缺陷
1. **A3 鉴权恒假 BUG**：基线早期学生版的 `validCodeHash` 为 32 位（MD5 长度），却用 SHA-256 算 64 位摘要比对，两者永远不等，教师鉴权实际上无法通过；且 `classflow-cloud.js` 硬编码明文口令 `isad-teacher-2026`。→ 改为完整 64 位 SHA-256 摘要 + 恒定时间比较，生产代码移除全部明文口令。
2. **A1/A3 代码孤岛**：早期 `checkStudentRoster()`/`teacherAuthCheck()` 写好未接入主流程。→ 抽成 UMD 模块（`lib/`）正式接入。
3. **脚本加载顺序**：本地数据层若先于云端加载会被覆盖回线上云端（违反数据边界）。→ 统一调整为「鉴权→校验器→云端→本地层→主程序」，本地层最后加载确保覆盖。

### 二、修改 / 新增文件
| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `classflow-cloud.js` | 修改 | 删除明文口令 `teacherCode`，改由 `CFAuth` 摘要校验 |
| `classflow.js` | 修改 | `confirmImport()` 接入 A1 校验（重复/非法学号行号/专业缺省/汇总）；`showImportSuccess()` 显示汇总与错误明细；发题记录答案索引；`showStats()` 增加正确率、空状态、CSV 导出（A4） |
| `html教材/*.html`（12 页） | 修改 | 每页在 `app.js` 之后注入鉴权/校验器/本地数据层脚本（方向4 教材嵌入，不改动 app.js） |
| `lib/teacher-auth.js` | 新增 | A3：SHA-256 摘要校验，同步/异步双接口，恒定时间比较，源码无明文 |
| `lib/roster-validator.js` | 新增 | A1：重复学号检测、行号提示、专业缺省、成功/跳过汇总（UMD） |
| `local/classflow-local.js` | 新增 | 本地数据层，接口与云端一致，含 A2 可靠性（去重/降级/补拉/防叠加），覆盖 window.ClassFlowCloud |
| `server.js` | 新增 | 零依赖 Node 服务：静态托管 + REST API + JSON 落盘，监听 0.0.0.0（局域网） |
| `tests/run-a1-a3.test.js` | 新增 | 15 条自动化测试用例（正常/边界/异常/安全/兼容） |
| `tests/test-output.txt` | 新增 | 真实运行输出证据 |
| `data/*.json` | 新增 | 过程化课堂数据（名单/考勤/弹幕/题目/答卷/审计） |

### 三、验证命令 & 结果
1. 语法检查：`node --check` 覆盖 classflow.js / classflow-cloud.js / app.js / server.js / lib/*.js / local/*.js → 全部通过 ✅
2. 自动化测试：`node tests/run-a1-a3.test.js` → 15/15 通过 ✅（见 `tests/test-output.txt`）
3. 浏览器集成断言（headless Chromium，真实教材页上下文）：A3 正确码通过/错误码拒绝、云端无明文、数据层=本地、A1 可用、主程序加载、dock 注入 → 7/7 PASS ✅
4. 端到端 API：静态首页 HTTP 200；发弹幕→发题→答卷→统计→落盘 JSON→审计留痕全链路通过 ✅
5. 回归：v1.0 五类功能（名单导入、考勤标记、上传、弹幕、练习）入口保留，教材九章页面正常加载 ✅

### 四、课堂过程化数据留存说明
- 路径：`data/` 下 `roster.json`/`attendance.json`/`danmaku.json`/`questions.json`/`answers.json`/`audit.json`，均为可读 JSON 文本，可纳入 Git。
- 频率：每次互动即时追加写盘（原子 rename），服务端记录 `created_at`。
- 隐私：名单含学号，遵循最小必要原则；对外导出时学号中间位脱敏。
- 冲突：单进程串行写 + 自增 id，避免并发覆盖。
- 边界：不连接任何线上云端，不写入生产数据（符合考试 1.2 第 3 条）。
