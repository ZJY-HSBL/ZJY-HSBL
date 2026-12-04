<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portfolio-dark.svg">
  <img width="100%" src="assets/portfolio-light.svg" alt="ZJY-HSBL — Build systems. Question assumptions.">
</picture>

<div align="center">

**海生不浪 · ZJY-HSBL**

[Personal website](https://zjy-hsbl.github.io/) &nbsp; / &nbsp; [知乎](https://www.zhihu.com/people/HSBLZHAOJY) &nbsp; / &nbsp; [All repositories](https://github.com/ZJY-HSBL?tab=repositories)

</div>

软件工程与人工智能方向，关注 **AI Agent、开发者工具、原生桌面软件、计算机视觉与科学计算**。从系统架构、算法实现到自动化测试、实验验证与版本发布，探索能够真正运行、持续演进的软件系统。

*Building intelligent systems and useful software, with an emphasis on sound architecture, measurable evidence and reproducible engineering.*

## 01 / Flagship projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/DevGuard-Agent"><img src="https://raw.githubusercontent.com/ZJY-HSBL/DevGuard-Agent/main/media/logo.svg" width="48" alt="Reforge"></a>
<h3><a href="https://github.com/ZJY-HSBL/DevGuard-Agent">Reforge</a></h3>
<sub>AI ENGINEERING · DEVELOPMENT PREVIEW</sub>
<p>证据驱动的软件修复 Agent 工作台。将代码检索、故障定位、隔离测试、候选补丁、回归验证与人工审批组织为可追踪的任务链路。</p>
<code>LangGraph</code> <code>FastAPI</code> <code>Vue</code> <code>Docker</code>
<p><sub>当前采用 scripted provider 验证流程，真实 LLM 接入尚待完成。</sub></p>
<a href="https://github.com/ZJY-HSBL/DevGuard-Agent">Explore project →</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/Renderfacet"><img src="https://raw.githubusercontent.com/ZJY-HSBL/Renderfacet/main/media/logo.svg" width="48" alt="Renderfacet"></a>
<h3><a href="https://github.com/ZJY-HSBL/Renderfacet">Renderfacet</a></h3>
<sub>DEVELOPER TOOLS · DEVELOPMENT PREVIEW</sub>
<p>面向 VS Code 的源码优先可视化开发层。连接实时页面预览、元素检查、HTML 源码定位、受控修改与组件模板插入。</p>
<code>TypeScript</code> <code>VS Code API</code> <code>HTML AST</code>
<p><sub>当前支持显式接入的本地网页，尚未发布 Marketplace 扩展。</sub></p>
<a href="https://github.com/ZJY-HSBL/Renderfacet">Explore project →</a> · <a href="https://github.com/ZJY-HSBL/Renderfacet/releases">Releases</a>
</td>
</tr>
</table>

## 02 / Software products

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/FolderBox"><img width="100%" src="https://raw.githubusercontent.com/ZJY-HSBL/FolderBox/main/images/screenshots/03-workspace-manager.png" alt="FolderBox running workspace manager"></a>
<h3><a href="https://github.com/ZJY-HSBL/FolderBox">FolderBox</a></h3>
<sub>WINDOWS DESKTOP · STABLE RELEASE</sub>
<p>将真实磁盘目录映射为桌面容器，支持文件操作、工作区快照与快速切换。</p>
<code>Python</code> <code>PySide6</code>
<p><a href="https://github.com/ZJY-HSBL/FolderBox/releases">Download & releases →</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/Iterduca"><img width="100%" src="https://raw.githubusercontent.com/ZJY-HSBL/Iterduca/main/docs/screenshots/overview.png" alt="Iterduca running network dashboard with demo data"></a>
<h3><a href="https://github.com/ZJY-HSBL/Iterduca">Iterduca</a></h3>
<sub>NETWORK ENGINEERING · DESKTOP CLIENT</sub>
<p>基于独立应用层与 Mihomo 核心适配器的网络路由客户端，支持配置管理、节点切换、连接监控与进程生命周期控制。</p>
<code>Python</code> <code>PyQt6</code> <code>Mihomo</code>
<p><a href="https://github.com/ZJY-HSBL/Iterduca/releases">Download & releases →</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/Celestial-Atlas"><img width="100%" src="https://github.com/ZJY-HSBL/Celestial-Atlas/releases/download/v0.7.0/CelestialAtlas-em-20240325-workbench.png" alt="Celestial Atlas native Earth–Moon workbench"></a>
<h3><a href="https://github.com/ZJY-HSBL/Celestial-Atlas">Celestial Atlas</a></h3>
<sub>SCIENTIFIC VISUALIZATION · PREVIEW</sub>
<p>原生三维天文可视化工作台，使用 NASA NAIF CSPICE、JPL 星历与真实天文纹理构建地月空间场景。</p>
<code>C++</code> <code>Qt6</code> <code>OpenGL</code> <code>SPICE</code>
<p><a href="https://github.com/ZJY-HSBL/Celestial-Atlas/releases">Windows preview →</a></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/ZJY-HSBL/Vitrunda">Vitrunda</a></h3>
<sub>NATIVE WINDOWS · INTERACTION PROTOTYPE</sub>
<p>探索低开销的原生桌面交互：热区唤出、DWM 模糊、阻尼动画与反向收回，无需 Electron 或浏览器运行时。</p>
<code>Rust</code> <code>Win32</code> <code>DWM</code>
<p><sub>当前为交互预览；完整液态玻璃渲染器仍在开发。</sub></p>
<p><a href="https://github.com/ZJY-HSBL/Vitrunda/releases">Preview releases →</a></p>
</td>
</tr>
</table>

<sub>FolderBox 与 Iterduca 截图采用演示数据；Celestial Atlas 截图来自项目发布版本。</sub>

## 03 / Research lab

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/StellarWeave"><img width="100%" src="https://raw.githubusercontent.com/ZJY-HSBL/StellarWeave/main/docs/results/real_spatial_v18/tile_block_recovery_intervals.png" alt="StellarWeave measured HST artificial-star recovery experiment"></a>
<h3><a href="https://github.com/ZJY-HSBL/StellarWeave">StellarWeave</a></h3>
<sub>ASTRONOMICAL IMAGE PROCESSING</sub>
<p>研究拥挤星场中的暗弱源检测、星源解混与测量可靠性。基于真实 HST 观测开展人工星注入、空间分块统计与跨星团对照。</p>
<p><sub>科研原型；现有证据不代表已训练神经网络或科学级测光能力。</sub></p>
<a href="https://github.com/ZJY-HSBL/StellarWeave">Experiments & evidence →</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ZJY-HSBL/Flowcore"><img width="100%" src="https://raw.githubusercontent.com/ZJY-HSBL/Flowcore/main/assets/flowcore-pipeline.svg" alt="FlowCore structured operators and parallel scan architecture"></a>
<h3><a href="https://github.com/ZJY-HSBL/Flowcore">FlowCore</a></h3>
<sub>NEURAL COMPUTATION · PARALLEL ALGORITHMS</sub>
<p>探索持久状态神经计算、结构化仿射动力学、动态路由与关联算子的并行前缀扫描。扫描具备 O(T) 算子组合次数与 O(log T) 依赖深度。</p>
<p><sub>科研原型；合成任务结果不代表通用模型优势或 GPU 加速。</sub></p>
<a href="https://github.com/ZJY-HSBL/Flowcore/blob/main/docs/RESULTS.md">Measured results →</a> · <a href="https://github.com/ZJY-HSBL/Flowcore">Source</a>
</td>
</tr>
</table>

## 04 / Selected publications

**First author**

- [Efficient Multi-Object Tracking in Traffic Surveillance based on Adaptive FairMot and Low-Confidence Matching](https://doi.org/10.1109/ISPP69262.2026.11542983) — ISPP 2026 · Multi-object tracking
- [A Lightweight Face Detection Framework Based on ShuffleNet and Coordinate Attention](https://doi.org/10.1109/GAIIS69281.2026.11519106) — GAIIS 2026 · Lightweight detection

**Journal papers**

- [SNEIF-YOLO11: A Lightweight Real-Time Framework for Fighting Behavior Detection](https://doi.org/10.1007/s11760-025-04731-2) — Signal, Image and Video Processing, 2025 · Second author
- [ABCP-YOLO11: An Attention-Enhanced Framework for Intelligent Fracture Detection](https://doi.org/10.1007/s11760-026-05303-8) — Signal, Image and Video Processing, 2026 · Fourth author

**Selected honors:** 2025 全国大学生数学建模竞赛国家二等奖 · 2025 全国大学生数学竞赛国家三等奖 · 2026 江苏省高等数学竞赛省二等奖

## 05 / Engineering toolkit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,pytorch,opencv,cpp,rust,qt,ts,vue,fastapi,docker,mysql,linux,git,github,githubactions,vscode&amp;perline=8&amp;theme=dark">
  <img src="https://skillicons.dev/icons?i=py,pytorch,opencv,cpp,rust,qt,ts,vue,fastapi,docker,mysql,linux,git,github,githubactions,vscode&amp;perline=8&amp;theme=light" alt="Python, PyTorch, OpenCV, C++, Rust, Qt, TypeScript, Vue, FastAPI, Docker, MySQL, Linux, Git, GitHub, GitHub Actions, VS Code">
</picture>

| Area | Tools & interests |
| :--- | :--- |
| Intelligent systems | PyTorch · OpenCV · LangGraph · AST-based code analysis |
| Application engineering | Python · C/C++ · Rust · TypeScript · Qt · Vue · FastAPI |
| Scientific computing | Numerical experiments · Computer vision · Parallel algorithms · OpenGL |
| Delivery & verification | Docker · Git · GitHub Actions · Automated testing · Releases |

## 06 / Building continuously

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ZJY-HSBL/ZJY-HSBL/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/ZJY-HSBL/ZJY-HSBL/output/github-contribution-grid-snake.svg" alt="GitHub contribution history">
</picture>

<div align="center">

<sub>Research with evidence. Engineer with discipline. Build for real use.</sub>

</div>
