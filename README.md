<p align="center">
  <a href="https://chromewebstore.google.com/detail/mira-translator/hmmllfdmkbmmfffjekhmmbhhfhhnocmn" target="_blank">
    <img src="images/logo.png" width="120px" height="auto" alt="Mira Logo">
  </a>
</p>

<h1 align="center">Mira Translator</h1>

<p align="center">
  <em>Ultra-lightweight (~300KB) AI Gateway — Vanilla JS for immersive reading, YouTube bilingual subs. Zero bloat, privacy-first.</em>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Version-3.5.8.610-blue" alt="Version">
  &nbsp;
  <img src="https://img.shields.io/badge/License-Source--Available-orange" alt="License">
  &nbsp;
  <a href="https://os9sur.github.io/mira-trans/">
    <img src="https://img.shields.io/badge/Official-Website-brightgreen" alt="Website">
  </a>
</p>

> ## ⚠️ 版权声明 / Copyright Notice
>
> **本仓库是 Mira Translator 唯一官方源码仓库。**
>
> **历史侵权记录（发生于本项目采用 AGPL-3.0 协议期间）：** 我们发现有人罔顾基本诚信与法律底线，未经授权复制了本项目当时基于 AGPL-3.0 协议发布的代码，并删除了 AGPL-3.0 协议声明、原始 README 及全部提交（commit）历史记录，虚假标注为 MIT 协议对外发布。**我们已就此提起版权侵权举报，并保留追究法律责任的权利。**
>
> 这种删除他人版权声明、抹去署名与提交历史、将他人心血据为己有的行为，是赤裸裸的窃取与欺骗，践踏了开源社区赖以生存的信任与诚信底线，也是对自己人格与职业操守的公然践踏!
>
> **⚡ 请注意：本项目自 2026 年 9 月 2 日（北京时间）起，已不再采用 AGPL-3.0 协议，现行许可条款请见 [LICENSE](LICENSE) 文件。在此日期之前发布的版本仍受 AGPL-3.0 条款约束；在此日期及之后发布的版本受当前 LICENSE 约束。** 我们建议任何试图复制、二次分发本项目代码的个人或组织，在行动前认真阅读并遵守当前 LICENSE 文件中的全部条款——未经授权不得修改后对外重新发布、不得更改品牌重新上架、不得擅自删除或篡改本项目的版权声明、README 文档或提交历史，避免因一时之利承担远超预期的法律后果。
>
> ---
>
> **This repository is the sole official source of Mira Translator.**
>
> **Historical infringement record (occurred while this project was licensed under AGPL-3.0):** We identified an unauthorized copy of code that this project distributed under AGPL-3.0 at the time, in which the AGPL-3.0 license notice, original README, and the entire commit history were removed, with the code falsely relabeled as MIT-licensed. **We have filed an official copyright infringement report regarding this matter and reserve the right to pursue further legal action.**
>
> Deleting another creator's copyright notice, erasing their attribution and commit history, and passing off their work as one's own is nothing short of theft and deception. It tramples on the basic trust and integrity the open-source community depends on to survive — and it is, above all, a public betrayal of one's own character and professional integrity.
>
> **⚡ Please note: as of September 2, 2026 (Beijing time), this project is no longer licensed under AGPL-3.0. Versions published before this date remain governed by AGPL-3.0; versions published on or after this date are governed by the current [LICENSE](LICENSE) file.** Anyone considering copying or redistributing this project's code is strongly advised to fully comply with the current LICENSE file — unauthorized redistribution of modified versions, rebranding, or deletion/alteration of the copyright notice, README, or commit history is prohibited — to avoid legal consequences that may far outweigh any short-term benefit.
>
> ---

<p align="center">
  <a href="https://chromewebstore.google.com/detail/mira-translator-immersive/hmmllfdmkbmmfffjekhmmbhhfhhnocmn"><img src="https://img.shields.io/badge/Chrome-4285F4?logo=googlechrome&logoColor=white" alt="Chrome"></a>
  <a href="https://microsoftedge.microsoft.com/addons/detail/ofhlbeoigddhlpompkgbmbdhpbffmife"><img src="https://custom-icon-badges.demolab.com/badge/Microsoft_Edge-2771D8?logo=edge-white&logoColor=white" alt="Microsoft Edge"></a>
</p>

> **⚠️ Firefox Support Discontinued**
>
> Mira Translator is no longer maintained for Firefox. No further updates or technical support will be provided, and continued functionality of the Firefox version is not guaranteed.
>
> **[Read why Firefox support was discontinued →](https://os9sur.github.io/mira-trans/72-hours-of-copy-paste.html)**

<br>

<p align="center">
  <img src="images/bird_screenshot.png" width="415" alt="Translation Preview">
  <img src="images/settings_screenshot.png" width="415" alt="Settings">
</p>

<br>

<p align="center">
  <img src="images/bird_screenshot.png" width="415" alt="Translation Preview">
  <img src="images/settings_screenshot.png" width="415" alt="Settings">
</p>

---

## 💡 Project Scope & Free Alternatives

If you are simply looking for a completely free, zero-setup AI translation tool, your current browser may already offer excellent built-in options:

* **Chrome Users:** The Gemini side panel provides convenient webpage reading and content analysis without additional setup.
* **Edge Users:** Copilot can analyze webpage content and help generate summaries, including for video content.

**So why develop Mira?**

I wanted a translation tool that was genuinely convenient to use, respected user privacy, and did not rely on unnecessary tracking or intermediary services.

Mira is built with a focus on privacy, simplicity, lightweight performance, and practical everyday use. It is an independent open-source project, continuously developed and maintained based on real-world usage.

If Mira fits your needs, you're welcome to use it according to the terms set out in the [License & Usage Terms](https://github.com/os9sur/MiraTranslator#license--usage-terms) section below.

As with any independently maintained project, compatibility may vary across websites and some issues may take time to address.


---

## Technical Overview

**Mira Translate** is a browser extension designed for translation tasks using user-provided API keys. It functions as an interface between the browser and translation services, allowing users to manage their own API configurations seamlessly.

This tool was created to fill the need for a functional, transparent, source-available bilingual translation utility that prioritizes simplicity and efficiency. It features a streamlined interface designed around specific workflows without the bloat of corporate software.

### Features

- **Lightweight & Efficient:** Built with vanilla JavaScript, with a core size of approximately 300KB+, designed to minimize resource usage while providing a full-featured translation experience.

- **Immersive Webpage Translation:** Translate web pages into bilingual layouts while preserving the original page structure as much as possible. Choose which parts of a page to translate, and use the visual element selector to include or exclude specific areas.

- **PDF & EPUB Translation:** Translate text-based PDF documents and EPUB e-books. Original mathematical formulas and symbols in PDFs are preserved. Scanned or image-only PDFs are not supported.

- **YouTube & X (Twitter) Video Subtitles:** Translate video subtitles on YouTube and X, with bilingual subtitle display. YouTube also supports subtitle preview and download, as well as word lookup and vocabulary saving directly from subtitles.

- **AI Subtitle Generation:** Use AI speech recognition to generate and translate subtitles for YouTube and X videos that do not have captions. AI-powered subtitle segmentation can also organize YouTube subtitles into more natural sentence breaks while preserving their original timing.

- **Subtitle Shadowing:** Practice speaking along with video subtitles to improve listening comprehension, pronunciation, and speaking fluency.

- **Multi-Engine & Custom API Support:** Compatible with OpenAI and OpenAI-compatible APIs, Claude, Gemini, DeepL, SiliconFlow, local models such as Ollama, and other supported services. Custom API endpoints are also supported.

- **Context-Aware AI Translation:** Uses surrounding text to understand context and produce more natural translations instead of translating isolated words or sentences.

- **Custom AI Translation Styles:** Configure different translation styles for individual websites, such as conversational wording for entertainment content or a more formal style for academic and professional material.

- **AI Sentence Analysis:** Analyze sentence structure, grammar, and expressions to better understand the original text.

- **AI-Generated Practice Tests:** Generate personalized exercises and tests based on words saved in your vocabulary notebook.

- **AI Image Recognition & Translation:** Send images from web pages to your selected AI service for text recognition and translation.

- **Vocabulary Notebook:** Save words and sentences from translated text, video subtitles, and other supported contexts for later review and organization.

- **Vocabulary Highlighting:** Automatically highlight saved vocabulary on web pages and in supported video subtitles, making it easier to recognize and review familiar words.

- **Daily Review Cards & Vocabulary Practice:** Review saved words with daily cards and practice exercises to reinforce memory and track learning progress.

- **Custom Glossary:** Define specialized terms and preferred translations to maintain consistent terminology across websites and technical or professional content. Glossary terms can also be highlighted automatically.

- **Flexible Translation Engine Assignment:** Assign different translation engines to individual tasks, including webpage translation, text selection, video subtitles, instant translation, and quick input.

- **Website-Specific Settings:** Configure translation behavior globally or individually for each website. Toggle automatic translation for the current site directly from the extension popup, with the choice remembered automatically.

- **Quick Translation Tools:** Translate selected text, words under the mouse cursor, and text entered in input fields. A quick translation window is also available for convenient access without leaving the current page.

- **Keyboard Shortcuts:** Customize shortcuts for common translation actions to fit your workflow.

- **Smart Caching:** Cache translation results to reduce repeated requests and improve responsiveness.

- **Cross-Device Synchronization:** Sync settings and saved vocabulary across devices through Google Drive, OneDrive, or WebDAV.

- **Privacy:** API keys are stored locally in the browser. Mira does not operate an intermediary translation server; requests are sent directly from the browser to the translation provider you configure.

**AI Service Requirements:** Mira does not provide free AI translation, built-in AI services, or usage credits. AI translation, sentence analysis, test generation, video speech recognition, and image recognition require an API key from a third-party provider. Pricing and usage limits depend on the provider you choose.

---

### **Design Philosophy**

Mira aims to provide the essential features needed for a practical translation workflow without overwhelming users with configuration options. Most of the functionality is already built in, while many technical details are handled automatically in the background to keep things simple.

You're still in control of the essentials: AI tones/personas, global or site-specific default toggles, translation scopes, styling, and hotkeys.

For AI translation, Mira batches multiple pieces of text into a single request whenever possible, helping reduce unnecessary API calls and improve translation efficiency.

----

## License & Usage Terms

This project is source-available under a custom license — **not** an OSI-approved open-source license. In short:

- ✅ You may view, study, and learn from the source code.
- ✅ You may run it for personal, non-commercial use.
- ✅ You may fork it using your platform's native fork feature to submit contributions (see below) — forks may not be packaged or distributed as an installable browser extension or end-user product.
- ❌ You may **not** modify and redistribute it, rebrand it, or republish it (under this or any other name) without a separate Commercial License.
- ❌ You may **not** remove or alter the copyright notice, README, LICENSE, commit history, or attribution.
- ❌ You may **not** use the source code to train or fine-tune any AI/ML model without a separate Commercial License.

Full terms: see [LICENSE](LICENSE). Commercial licensing inquiries: [mira.studio@proton.me]

### Contributing

By submitting a PR, you agree to the Developer Certificate of Origin (DCO) and the contribution terms set out in [LICENSE](LICENSE), Section 8 — in short, you confirm you have the right to submit the contribution, and you grant the project owner the right to use, modify, and (where applicable) commercially (sub)license it as part of the Software.

## 许可与使用条款

本项目采用自定义的 **Source-Available（源码可见）** 许可协议，**并非** OSI 认证的开源许可证。简要说明：

- ✅ 可以查看、学习、研究源代码。
- ✅ 可以将其用于个人、非商业用途。
- ✅ 可以使用平台原生 Fork 功能 fork 本仓库以提交贡献（见下方说明）——fork 不得被打包或分发为可安装的浏览器扩展或终端用户产品。
- ❌ 未经单独商业许可，**不得**修改后重新发布、更改品牌，或以任何名称重新上架发布。
- ❌ **不得**删除或篡改版权声明、README 文档、LICENSE 文件、提交历史或署名信息。
- ❌ 未经单独商业许可，**不得**将源代码用于训练或微调任何 AI/机器学习模型。

完整条款请见 [LICENSE](LICENSE) 文件。商业授权咨询：[mira.studio@proton.me]

### 贡献说明

提交 Pull Request 即表示你同意《开发者原创声明》（DCO）以及 [LICENSE](LICENSE) 文件第8条所述的贡献条款——即你确认拥有权利提交该贡献内容，并授予项目所有者使用、修改及（在适用情况下）进行商业转授权的权利，将其作为本软件的一部分。

---

© 2026 **David Bai**. Licensed under a custom [Source-Available License](LICENSE). Commercial licensing available — see LICENSE for details.
