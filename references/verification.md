# 集成核验

## agent-note-cli 源码移植（2026-11-02）

- 会话处理直接导入移植的原 `brief()` 与完整后端，不依赖全局 agent-note CLI。初次移植锁定 v0.6.0 / `fb36670545980f89f3ecd0b1d330a796b79f1fa5`，当时 60 个源文件原样保留在 `vendor/agent-note`，逐文件对照上游 Git 通过；嵌套 provenance、规则、许可证、依赖和锁文件完整保留。
- `sync_agent_note.mjs` 按提交同步源码，跟随 service 的相对模块依赖；校验上游与内层来源记录。合成 Git 仓库测试验证新增／退役模块、重复同步、锁文件变化、构建失效、本地修改保护和并发同步拒绝。上游工作区的未提交改动不进入快照。
- 146 项 Python unittest、6 项 Two Hours 源码集成测试、52 项原上游核心测试及两份 UI JavaScript 语法检查通过。doctor 检查移植源码、构建产物、运行依赖和 Node.js >=22.16，不调用模型。
- 集成测试使用上游原有模拟响应运行摘要、索引合成、深读分析、核查和成文 5 个阶段；和直接调用上游 service 的正式索引、深读、证据及 provenance 一致。只读复用没有新模型调用，证据变化返回 stale 与退出码 2，互斥参数和取消信号按约定处理。
- 迁移到带空格的独立目录并从其他 cwd 运行后，工作流与更新检查均通过。修复入口对系统符号链接路径的判断；`.gitattributes` 保持 vendored 文件字节一致，生成物在本机构建并校验哈希。此验证在 macOS / Node 26 完成，不代表其他平台均已手工验收。
- 演练仅使用隔离的合成来源，未调用真实分析模型或重新验收录屏、ASR 与跨会话派发。上游破坏性 API 变更仍需通过构建和兼容测试后接入。

## v0.3.0 发布检查（2026-10-27）

- 122 项 Python unittest、14 项内置 Traceink 测试及两份 UI JavaScript 语法检查通过。覆盖自适应看板、独立阅读状态、录制身份、内存压力退出、统一审核、自动输入授权、撤销、回执与重复派发保护。
- 审阅改进经浏览器检查。桌面宽屏可在首屏显示 5 张工作卡与 1 篇阅读；窄窗切换阅读与工作区域，内容超出可读密度后分页。设置、提示说明、统一审核与自动模式结果均使用虚构演练数据核验。
- 独立发布审查检查代码差异、候选素材与最终媒体哈希。排除选型草稿、私人运行数据和本地 QA 中间产物；知识库路径采用当前用户主目录，不固定开发者用户名。
- 从暂存树生成干净归档，在临时目录完成 Cubox 官方安装、依赖 doctor 和 8 张虚构卡的报告渲染；归档中未包含上述排除项。
- 演示保留制作时的产品界面快照，没有为此次发布重新渲染视频，也未演示自动派发。补齐捕获脚本的新 API fixture 与工具栏可访问名称选择器。
- 没有重测干净 macOS 用户下的权限授予、实际屏幕和麦克风采集、ASR 质量或真实自动派发。当前仍需原生宿主等待与执行，不具备持久唤醒能力。

## 独立发布 v0.2.0（2026-10-24）

- 59 项 Two Hours Python 测试通过，覆盖随包依赖优先级及 Cubox binary 缺失检查；两份 UI JavaScript 语法与 Skill frontmatter 校验通过。
- 内置 Traceink 14 项测试通过。AM 从锁定源码与 lockfile 重建后，与随包 renderer 完全一致。
- 发布前独立审查发现 AM 内嵌依赖许可缺口，已补齐 dagre、graphlib、Marked、Temml 与 Apache 许可原文；runtime/source 字节保持不变。
- 独立临时安装副本使用内置四组件：Cubox 官方安装器成功下载 v1.0.10，runner 版本检查通过；Blurt doctor/record help 通过；内置 AM 生成 8 张虚构卡且 0 warnings；默认 Blurt 路径的本地 bridge 启动并成功返回页面。
- 桌面 1280×800 和窄窗 419×794 检查：8 卡全部在首屏、页面无滚动，便利贴位于卡片区上方。详情编号居中、图标可访问、红叉关闭；文字意见保存、已审阅状态、刷新持久化、Esc 与焦点恢复均通过。
- 本机一次真实使用完成了录音、转录、统一审核、用户编辑确认、跨会话原生发送及真实回执。该验证不代表新设备权限已获准，也不把任务送达等同于下游完成；私人证据不随包发布。
- 未验证 Windows/Linux 的完整录制链路、未从 Go 源码重建 Cubox，未配置持久 loop。Cubox 安装器沿用上游 HTTPS 下载流程，没有额外 checksum 校验。

以下是早期集成的历史记录，其当时未实跑的范围由本节更新。


## 统一审核更新（2026-10-24）

- 57 项 Python unittest、两份 JavaScript 语法检查和 Skill frontmatter 校验通过。
- 独立审查及隔离探针验证最终编辑与目标进入 claim、原始证据不变、来源和图片变化失效、重复确认不重发、全部暂缓及中断写入恢复。
- 浏览器使用明确标记的演练数据：修改指令、将既有会话目标改为项目、补充问题回答，一次确认后生成两个准确批次；原始 Blurt 仍为 reviewed:false，没有 claim 或外部发送。
- 收起及刷新可恢复草稿；待答问题阻止确认；原始圈画图片在同页加载。1280×720、1024×768、390×844 的审核窗口无页面横向溢出，确认区保持在视口内。
- Two Hours 入口不再调用 Blurt review.py。原录制/ASR 未重跑，本次没有向真实会话发送任务；真实新录音到统一确认的完整链路仍需下一次使用验证。

以下为旧版首次集成的历史记录，其中双阶段确认已被上述统一审核替代。

## 首次集成

日期：2026-10-24，macOS / Codex 本地宿主。

## 已执行

- 39 项 Python unittest 通过。覆盖日期边界、来源与 panel 校验、空范围结果、loopback 同源防护、固定录制命令、成功/取消/失败分支、重复点击、启动失败重试、批准追加与持久化、目标分组、旧批准失效、并发 claim、回执错误检测。
- JavaScript `node --check` 通过；仓库 `validate_skills.py` 通过。
- answer-me-with-html 0.5.7 / `fa42f5c15acfc4946d5f5bb314b35476a5a5cda9` 真实渲染三个 panel，STE 0 warnings。安装它的原始技能包，没有修改 renderer。
- 本地浏览器真实打开经 CSP hash 注入的报告。检查录制按钮、panel ID、目录、分发清单、完整指令展开入口；控制台无 error/warn。
- 隔离演练数据的 B1 批次在页面确认后，服务回传 approved 事件；刷新仍保留已批准项，B2 可随后追加批准。没有调用消息发送或新建会话工具。
- 默认桌面窗口和 390×844 窄屏检查；窄屏 document width = viewport width = 390，无横向溢出。修复新工具栏遮挡原生 HTML 批注工具的问题。
- doctor 验证 Node.js、uv、Traceink、Cubox、Blurt 与 renderer 可发现。Cubox auth status 为 connected。Blurt doctor 显示 ffmpeg 和本地 SenseVoice 已配置、模型已下载。
- 独立审查发现两项恢复缺陷：录制子进程尚未启动便失败后不能重试；部分批准后不能批准剩余项。均已修复并加入回归。另补充录制后新增去向的目标表，保持报告冻结并让新目标进入批准快照。

## 未执行及解释边界

- 本轮没有重新读取用户真实历史会话或 Cubox 正文；页面内容是明确标记的功能演示。实际跨会话分组与收藏内容质量需在首次真实调用中验证。
- 没有启动麦克风或屏幕录制，也没有实跑用户录音的 ASR / 帧理解 / Blurt 人工审核。录制生命周期程序测试使用替身，不证明本机录屏权限已通过。
- 没有向真实 Codex 会话派发、创建真实项目任务，或创建 loop。原生工具参数、授权绑定与回执处理已测试，完整人工审阅到真实执行的链路尚未试用。
- 本地桥接不能让已结束的 Codex 回合自动恢复。首次实用应保持原会话运行并等待录音及审核。
- 未复刻 GitHub 展示网页。复用的是用户指定仓库的 HTML renderer；clone-website 的浏览器检查方法用于核验本地报告，而非声称视觉复刻。
- 模型 token 与完整人机周期耗时 unavailable；没有进行效率提升或“两小时足够”的实测。

## 2026-11-03 workflow 来源回归

- 修复在 Agent Notebook 共享扫描器与 agent-note-cli service 形成提交，再用现有同步脚本移植到 Two Hours；SOURCE.json 与嵌套 backend/provenance.json 保留实际 Git 提交及逐文件哈希。原主工作区与上游未提交改动没有纳入。
- 可复现夹具来自 dynamic-workflow 0.4.2 的 launch/status JSON、Claude Bash tool_use/tool_result 和 Codex session_meta 协议；没有调用真实模型或创建真实工作流。父来源、子来源、原生后代、无关同目录会话、冲突与缺失来源、旧会话恢复、索引、深读、导航、缓存及 stale 均有回归。合成模型仅验证接口和流程，不能推定真实模型质量。
- 来源支持以锁定提交和测试为准。录制截图包含 Cursor，与上游 main 已合并代码一致；v0.6.0 tag 本身不含它。没有声称本机 Cursor 登录或真实 compiler 已实测。

## 2026-11-04 Windows 入口与安装

- `work_review.mjs`、`sync_agent_note.mjs` 的入口判断改为两边都取 `fs.realpath` 后比较。Windows 上 `fs.realpath` 会展开 8.3 短名（如 `RUNNER~1`），`import.meta.url` 不展开，旧写法两边不等，脚本不执行且返回 0。新增回归测试用符号链接加 `--preserve-symlinks-main` 构造同类路径差异，在 Linux 上修复前失败、修复后通过；Windows 8.3 场景本身由 Windows CI 验证。
- 文档、doctor 的 `work_review_setup` 和 Windows CI 中的 `npm ci` 改为 `npm ci --ignore-scripts`。锁文件里带安装脚本的只有 esbuild（预编译平台包随 optionalDependencies 安装，构建不依赖其 postinstall）和仅限 macOS 的 fsevents；Linux 上用 `--ignore-scripts` 安装后 `--build`、`--check` 和测试均通过。
- Windows CI 的 JavaScript 步骤加 `$PSNativeCommandUseErrorActionPreference = $true`。之前 PowerShell 只按最后一条命令的退出码判定，d6a28bb 的 run 41672848137 中 `work_review.test.mjs` 失败（7 项中 1 项），步骤仍显示成功。
- 已知问题：上游 `vendor/agent-note/backend/upstream/tests/agent-sessions.test.ts` 有 4 个用例在 bc52fac 的 Windows CI（run 41671062239）失败：Copilot 浅层历史（路径分隔符 `C:/` 与 `C:\` 混用）、Git worktree 的 repositoryPath（同类分隔符差异）、合并模型摘要（模拟 fs 按字符串匹配路径，标题为 undefined）、Cursor 项目 slug（`C:` 被解析成 `:`，ENOENT）。d6a28bb 同步的上游夹具只在测试里对路径做 `path.resolve` 归一，Windows CI 上 66/66 通过；上游扫描器返回的路径分隔符本身没有改。本仓不改 vendored 源码，留待上游处理。

## 2026-11-04 图解回归

- 原 PR 的离线 Python suite 共 199 项，跳过 34 项；三轮中两轮有 1 项失败，均为 `test_settings` 的保留期用例，main 上同样偶发，原因是同一时刻写入的文件 mtime 相同；平台相关用例按平台跳过，本机验证不代替 Windows 实机结论。
- 图计划随 render 自动检查快照哈希、pointer、摘录、panel 归属、当前节点、状态性质及连续回放。普通无图卡、代码中字面标记、代码块里的 `## A1` 标题、错误来源、截取半句的摘录、非对象条目、篡改快照、断开的路径及把建议写成结果均有回归。已将方法写入 SKILL、报告合同及独立图解指引，并提供可运行合成例子。
- 私有 A5 来源回放生成总览和两张纵向路径图。独立审查核对了六处原文、节点、条件、反证和未知；页面在桌面与 420px 窄屏检查，Esc 返回卡片且未改变待审阅状态。宽总览可横向定位，关键路径有独立静态图。原文及回放长度仍有 renderer 的编辑提示，未改写来源来消除这些提示。
- 此次图解明确限定为 2026-11-02 来源截面。结构/摘录核验不替代语义审阅，也不构成真实模型质量评测、TLA+ 模型检查或当前仓库状态结论。
