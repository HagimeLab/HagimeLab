<!-- 顶部 Banner：可随时替换为你的自定义头图 -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:282a36,100:44475a&height=180&section=header&text=HaGime&fontSize=56&fontColor=f8f8f2&animation=fadeIn&fontAlignY=38&desc=Systems%20%26%20Edge-AI%20Engineer%20%C2%B7%20Local-First%20Builder&descAlignY=62&descSize=16" alt="HaGime Banner" />
</p>

<table>
  <tr>
    <td width="64%" valign="top">
      <h3 align="center">✦ 你好，我是 HaGime / Hi, I'm HaGime ✦</h3>
      <p align="center">
        <b>端侧 AI 与系统工程开发者 · 本地优先实践者</b><br/>
        <sub>Systems & Edge-AI Developer focused on on-device inference, local-first apps, and cross-platform tooling</sub>
      </p>
      <p align="center">
        <sub><i>“当知识没有壁垒，算力留在端侧。”</i></sub><br/>
        <sub><code>没招了，真的没招了</code></sub>
      </p>
      <p align="center">
        <a href="https://github.com/HagimeLab"><img src="https://img.shields.io/badge/GitHub-HagimeLab-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
        <img src="https://img.shields.io/badge/Rust-Edge_AI-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Rust"/>
        <img src="https://img.shields.io/badge/Go-Systems-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go"/>
        <img src="https://img.shields.io/badge/Android-JNI_%2F_WebView-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android"/>
      </p>
    </td>
    <td width="36%" align="center" valign="middle">
      <img src="https://avatars.githubusercontent.com/u/225320656?v=4" width="165" style="border-radius: 12px;" alt="HaGime Avatar" /><br/>
      <sub><b>HaGime (@HagimeLab)</b></sub><br/>
      <sub>Rust · Go · ONNX Runtime · Android</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h3>🌸 关于我 / About Me</h3>
      <blockquote>
        “把复杂的推理与系统能力，做成轻量、离线、开箱即用的工具。”<br/>
        <sub><i>"Bringing inference and systems engineering down to local, lightweight, offline-first tools."</i></sub>
      </blockquote>
      <ul>
        <li>🦀 专注 <b>端侧离线推理</b>：基于 Rust、ONNX Runtime 与 C++/NEON 探索端侧 ASR 与轻量大模型部署</li>
        <li>📱 热衷 <b>Local-First 应用</b>：构建不依赖云端绑架的 Android 混合架构（Java + WebView + JNI + MCP）</li>
        <li>🐹 折腾 <b>系统与网络工具</b>：使用 Go 与跨平台脚本打造轻量代理核心与桌面端工具链</li>
        <li>🛠️ 工程信条：重基准测试、重实际落地，写能稳定跑在自己设备上的代码</li>
      </ul>
    </td>
    <td width="45%" valign="top">
      <h3>⚡ 当前聚焦 / Current Focus</h3>
      <table>
        <tr>
          <td><b>🎙️ 端侧语音</b></td>
          <td>Zipformer-Transducer 离线字幕推理与 Android JNI 封装</td>
        </tr>
        <tr>
          <td><b>📚 本地学习</b></td>
          <td>Android 本地题库、AI 答疑、离线 ASR 字幕与本地 MCP 服务</td>
        </tr>
        <tr>
          <td><b>🌐 网络核心</b></td>
          <td>Go 轻量代理核心与多端客户端适配</td>
        </tr>
        <tr>
          <td><b>🤖 AI 工作流</b></td>
          <td>Agent 协同开发、本地 CPU 大模型推理与自动化工具</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

<h3>🛠️ 技术栈 / Tech Stack</h3>
<table>
  <tr>
    <td width="50%" valign="top">
      <b>Languages</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=rust,go,java,js,py,cpp" alt="Languages" />
    </td>
    <td width="50%" valign="top">
      <b>Mobile, Web & Runtime</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=androidstudio,kotlin,html,css" alt="Mobile and Web" /><br/><br/>
      <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime"/>
      <img src="https://img.shields.io/badge/MCP-Local_Server-111111?style=flat-square" alt="MCP"/>
      <img src="https://img.shields.io/badge/WebView_&_Cronet-4285F4?style=flat-square" alt="WebView"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Systems & Scripting</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=linux,powershell,bash" alt="Systems" />
    </td>
    <td width="50%" valign="top">
      <b>Tools & Workflow</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=git,github,vscode" alt="Tools" />
    </td>
  </tr>
</table>

<h3>🚀 代表项目 / Featured Projects</h3>

#### 1. [`xasr-onnx-rs`](https://github.com/HagimeLab/xasr-onnx-rs) ⭐
> 基于 Rust 与 ONNX Runtime 的 X-ASR (Zipformer-Transducer) 端侧离线字幕推理框架
- 使用纯 Rust 驱动 ONNX Runtime 实现低延迟离线语音识别推理，兼顾内存安全与执行效率
- 同时支持 **桌面端 CLI** 与 **Android JNI** 原生调用，面向端侧离线字幕与本地化语音场景
- 核心技术栈：`Rust` · `ONNX Runtime` · `Zipformer-Transducer` · `Android JNI`

#### 2. [`GIme`](https://github.com/HagimeLab/GIme) ⭐⭐
> 「当知识没有壁垒」本地优先的 Android 智能刷题与学习助手
- 采用 **Java + WebView/Cronet** 混合架构，坚持本地优先数据存储与离线可用体验
- 集成多格式题库导入、DeepSeek / OpenAI API 智能答疑、学习计划与记忆卡片（Flashcards）
- 内置基于 `sherpa-onnx` 的视频离线 ASR 字幕能力，并提供**本地 MCP 服务**以打通 AI Agent 协作

#### 3. [`SiphonGe`](https://github.com/HagimeLab/SiphonGe)
> 轻量级 Go 代理核心与跨平台客户端
- 以 Go 为核心构建高性能、低占用的网络代理内核
- 结合桌面端交互界面与多平台脚本工具，持续推进跨平台客户端体验优化

<details>
<summary>✨ 其他折腾与关注方向 / Side Projects & Explorations</summary>

### 📊 GitHub 数据 / GitHub Analysis

<img src="https://streak-stats.demolab.com/?user=HagimeLab&amp;theme=tokyonight&amp;hide_border=true" alt="HagimeLab Streak Stats" height="175" />
