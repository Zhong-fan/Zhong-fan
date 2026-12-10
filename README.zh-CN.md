<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;size=28&amp;duration=3200&amp;pause=900&amp;color=2F81F7&amp;center=true&amp;vCenter=true&amp;repeat=true&amp;width=760&amp;height=55&amp;lines=Hello%21%20Remember%20to%20eat%20lunch%21%20%F0%9F%91%8B%3BBaking%20bread%20%26%20making%20milk%20drinks%3BStill%20honing%20my%20sleep%20skills%20%F0%9F%98%B4" alt="Hello! Remember to eat lunch! 👋; Baking bread &amp; making milk drinks; Still honing my sleep skills 😴" />
</p>


<p align="center">
  <a href="https://x.com/Jidechizhongfan"><img src="https://img.shields.io/badge/X-%40Jidechizhongfan-000000?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="X: @Jidechizhongfan" /></a>
</p>

## 技术栈

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java" height="32" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" height="32" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript" height="32" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" height="32" />
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&amp;logo=rust&amp;logoColor=white" alt="Rust" height="32" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="32" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js" height="32" />
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&amp;logo=vuedotjs&amp;logoColor=white" alt="Vue.js" height="32" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="32" />
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&amp;logo=dotnet&amp;logoColor=white" alt=".NET" height="32" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white" alt="GitHub Actions" height="32" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker" height="32" />
</p>

---

## 贡献

<p align="center">在若干个仓库中已合并的部分工作</p>

### [google-colab-cli](https://github.com/googlecolab/google-colab-cli) <a href="https://github.com/googlecolab/google-colab-cli/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/googlecolab/google-colab-cli" height="20" /></a> <img alt="Official Google project" src="https://img.shields.io/badge/Google-official-4285F4?style=flat-square&amp;logo=google&amp;logoColor=white" height="20" />

- **修复了 Google 官方 Colab CLI 中 [`colab ssh` 在所有新运行时上失败的问题](https://github.com/googlecolab/google-colab-cli/pull/325)**：运行时从 2026-12-02 起会以 HTTP 403 拒绝 `/colab/ssh` 升级请求携带的 `Origin` 头，而 `websocket-client` 默认就会带上它，现在客户端不再发送该头（[#320](https://github.com/googlecolab/google-colab-cli/issues/320)）。

### [REA](https://github.com/morluto/rea) <a href="https://github.com/morluto/rea/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/morluto/rea" height="20" /></a>

- **实现了 [.NET 单文件 bundle 的检查与解包](https://github.com/morluto/rea/pull/3787)**：`inspect-artifact`、`extract-artifact` 及其 MCP 等价工具现在能清点并导出 PE、ELF、thin Mach-O 三类 apphost，覆盖 v1.0、v2.0、v6.0 三种头格式，包括 raw-DEFLATE 压缩成员（[#2352](https://github.com/morluto/rea/issues/2352)）。
- **为 Ghidra 新增了 [裸 NMOS 6502 分析支持](https://github.com/morluto/rea/pull/2079)**：针对显式选择的无文件头 6502 镜像，处理装载地址，并对照原始文件字节做校验。
- **修复了 [Ghidra 反编译中的文件偏移解析](https://github.com/morluto/rea/pull/2101)**：反编译出的函数现在能映射回原文件中的正确位置。
- **参与修复了内联 `Evidence` 准入**：在解析前拒绝 accessor 与可执行数组元素，并为数组准入设定上界。该工作已并入 [#3613](https://github.com/morluto/rea/pull/3613)。
- **实现了经典 iNES 容器区域的检查与抽取**（[#2087](https://github.com/morluto/rea/pull/2087)），经 [#2816](https://github.com/morluto/rea/pull/2816) 合入主线。
- **修复了 [Windows 上 Ghidra 的 JDK 发现](https://github.com/morluto/rea/pull/14654)**：`JAVA_HOME` 未设置时通过调用方的 `PATH` 解析 `java.exe`，不再以 `runtime_unavailable` / Win32 87 失败（[#14611](https://github.com/morluto/rea/issues/14611)）。
- **实现了 [Windows 便携运行时](https://github.com/morluto/rea/pull/2136)**：可整目录搬移的 x64 包，带 PowerShell / 批处理启动器，保持 CLI 参数、对象管道与原始 stdin/stdout 语义，支持普通 UNC 根路径和 localhost UNC 别名；离线或隔离机器不装 npm、不下载依赖也能运行（refs [#1316](https://github.com/morluto/rea/issues/1316)）。
- **把 [WSL2 记录为 Kuna provider 在 Windows 上的可用路径](https://github.com/morluto/rea/pull/18346)**：主机不支持时的提示现在会点名 WSL2，同时仍然明确拒绝原生 Windows（[#18241](https://github.com/morluto/rea/issues/18241)）。

### [CC Switch](https://github.com/farion1231/cc-switch) <a href="https://github.com/farion1231/cc-switch/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/farion1231/cc-switch" height="20" /></a>

- **修复了[工具探测失败后的缓存与重试](https://github.com/farion1231/cc-switch/pull/8396)**：失败结果不再和成功结果一起缓存十分钟，超过 30 秒即可在重新进入页面、窗口聚焦或恢复可见时重查，页面可见时还会自动重试一次；版本缺失改为显示「未检测到」，不再等同于未安装并挡住安装入口。
### [claude-mem](https://github.com/thedotmack/claude-mem) <a href="https://github.com/thedotmack/claude-mem/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/thedotmack/claude-mem" height="20" /></a>

- **让失败后的 [Chroma 删除清理可以重试](https://github.com/thedotmack/claude-mem/pull/5673)**：断连期间没清掉的文档会记入同步检查点，由下一次 backfill 或首次重连消费（[#5664](https://github.com/thedotmack/claude-mem/issues/5664)）。
- **把 [「~10x token 节省」的说法](https://github.com/thedotmack/claude-mem/pull/5889) 换成了实测的单条结果体积比**，覆盖 README、架构与用法文档、mem-search skill 和 MCP 工具描述（[#4138](https://github.com/thedotmack/claude-mem/issues/4138)）。
- **让 MCP [`save_memory` 遵守 `CLAUDE_MEM_EXCLUDED_PROJECTS`](https://github.com/thedotmack/claude-mem/pull/6105)**：把调用方的 checkout 传下去，被排除项目的笔记会被拒绝写入，并在回复里说明原因（[#6098](https://github.com/thedotmack/claude-mem/issues/6098)）。
- **把 [Chroma 同步状态的逐行写入](https://github.com/thedotmack/claude-mem/pull/6204) 合并为每 250ms 一次落盘**，把大规模 backfill 的 O(n²) 写入压成有界写入，崩溃恢复语义不变（[#6203](https://github.com/thedotmack/claude-mem/issues/6203)）。
- **让 [hook-spool 的排空改为异步、有界](https://github.com/thedotmack/claude-mem/pull/6260)**（每批 256 条并行读取），断连积压不再阻塞 worker 的事件循环（[#6247](https://github.com/thedotmack/claude-mem/issues/6247)）。
- **在 processing status 里[暴露过期的 live-observer 输入](https://github.com/thedotmack/claude-mem/pull/6394)**，安装方可以判断 observer 丢掉了多少排队工作，而不只是看到日志里一条 prune 警告（[#6391](https://github.com/thedotmack/claude-mem/issues/6391)）。
- **让 [setup 的 98% 等待变得可操作](https://github.com/thedotmack/claude-mem/pull/6700)**：扫描行会显示仍在进行的刷新步骤，Continue 按钮可立即结束等待，刷新在后台继续（[#6618](https://github.com/thedotmack/claude-mem/issues/6618)）。

### [Super Productivity](https://github.com/super-productivity/super-productivity) <a href="https://github.com/super-productivity/super-productivity/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/super-productivity/super-productivity" height="20" /></a>

- **让重复任务保留优先级**：新增序列级默认值，会延续到后续实例，同时保留单个任务的覆盖设置（[#10821](https://github.com/super-productivity/super-productivity/pull/10821)）。
- **修复了项目分组标题上的前后任务导航**：快捷键可以跨分组继续跳转（[#10822](https://github.com/super-productivity/super-productivity/pull/10822)）。
- **把 [Electron 休眠/恢复回归测试接入了 CI](https://github.com/super-productivity/super-productivity/pull/11911)**：真实主进程的 suspend/resume 路径会针对打包后的应用运行，而不只在本地跑（[#11895](https://github.com/super-productivity/super-productivity/issues/11895)）。

### [Ludusavi](https://github.com/mtkennerly/ludusavi) <a href="https://github.com/mtkennerly/ludusavi/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/mtkennerly/ludusavi" height="20" /></a>

- **让重复项筛选更容易清除**：匹配的游戏被隐藏或冲突解决后，状态行的徽标仍然保留，备份与恢复都适用（[#655](https://github.com/mtkennerly/ludusavi/pull/655)）。
- **保存文件读不出来时保留上一份备份**：simple 与 zip 两种格式都先把文件写到唯一的临时文件，全部读取成功后才替换旧备份；读取失败时旧备份和 mapping 保持原样（[#675](https://github.com/mtkennerly/ludusavi/pull/675)，修复 [#666](https://github.com/mtkennerly/ludusavi/issues/666)）。

### [ooosplat](https://github.com/ooolabdev/ooosplat) <a href="https://github.com/ooolabdev/ooosplat/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/ooolabdev/ooosplat" height="20" /></a>

- **改进了 FFprobe 预检诊断**：区分引擎启动失败与无效视频输入，在创建项目前保存诊断日志，并展示详细的引擎健康信息（[#54](https://github.com/ooolabdev/ooosplat/pull/54)）。

### [OpenPI](https://github.com/openpi-dev/openpi) <a href="https://github.com/openpi-dev/openpi/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/openpi-dev/openpi" height="20" /></a>

- **让网页端的 [Plan Ready 交接真正可用](https://github.com/openpi-dev/openpi/pull/634)**：准备好的计划可以直接从界面继续执行。

### [Seiso](https://github.com/scarletkc/seiso) <a href="https://github.com/scarletkc/seiso/stargazers"><img alt="GitHub stars" src="https://badgen.net/github/stars/scarletkc/seiso" height="20" /></a>

- **把诊断信息关联到带版本的规则文档**：JSON 与 SARIF 输出可以直接打开某条发现对应的说明（[#22](https://github.com/scarletkc/seiso/pull/22)）。
- **缓存了重复前缀的排序键**，避免规则评估时重复计算（[#88](https://github.com/scarletkc/seiso/pull/88)）。
- **从仓库根目录解析 GitHub annotation 路径**，让标注指向正确的源文件（[#89](https://github.com/scarletkc/seiso/pull/89)）。
- **让继承的配置列表可以累加**：子配置能够扩展父级列表（[#38](https://github.com/scarletkc/seiso/pull/38)）。

[更多已合并的贡献](https://github.com/pulls?q=is%3Apr+author%3AZhong-fan+is%3Amerged)


## 访客

![访客数](https://count.getloli.com/@Zhong-fan)

---

<details open>
<summary><b>🐍 贡献贪吃蛇</b></summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Zhong-fan/Zhong-fan/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/Zhong-fan/Zhong-fan/output/github-contribution-grid-snake.svg" alt="贡献记录生成的贪吃蛇动画" width="100%" />
  </picture>
</p>

</details>
