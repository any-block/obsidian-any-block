> **This repo is the distribution repo for the Obsidian plugin.** Development and the release
> build happen in the main repo [any-block/any-block](https://github.com/any-block/any-block); the contents here are synced
> from it. Please open issues / PRs there, and star the main repo instead of this one.
>
> Compared with the main repo, two things differ:
>
> - Code unrelated to the Obsidian version (VuePress, Markdown-it, the web App, …) is not included,
>   so Obsidian's automatic review only has to cover what actually ships with the plugin.
> - The shared core module `src/ABConverter` is not inlined as source but consumed from its published
>   npm package `@anyblock/any-block-core`. The plugin review rules expect Obsidian's own APIs (e.g.
>   `sanitizeHTMLToDom` instead of `innerHTML`); a module that also runs outside Obsidian
>   (Markdown-it, the web app) cannot use those, and as an npm dependency it keeps its own style.
>
> The released `main.js` is still built in the main repo.
>
> **本仓库是 Obsidian 版的发布仓库。** 开发与构建都在主仓库 [any-block/any-block](https://github.com/any-block/any-block)，
> 这里的内容由主仓库的工作流自动同步；issue / PR 请提到主仓库，star 也请给主仓库。
>
> 相比主仓库有两处不同：
>
> - 去除了 VuePress、Markdown-it、网页版 App 等与 Obsidian 版无关的代码，Obsidian 的自动审查
>   因此只需要覆盖插件本身。
> - 通用核心模块 `src/ABConverter` 不再以源码形式放在仓库里，改为依赖它发布的 npm 包
>   `@anyblock/any-block-core`。插件的审查规则默认使用 Obsidian 提供的 API（例如用 `sanitizeHTMLToDom`
>   代替 `innerHTML`），而这个模块还要跑在 Markdown-it、网页版等非 Obsidian 环境里、用不了
>   这些 API；作为 npm 依赖它保留自己的写法。
>
> 正式发布的 `main.js` 仍由主仓库编译。

<p align="center" style="margin-bottom: 20px">
  <img width="128" src="./docs/assets/icon.png">
</p>

<h1 align="center">AnyBlock</h1>

<p align="center">
  <strong>A module/plugin for parsing and rendering highly versatile Markdown extensions</strong><br>
  <sub>You can flexibility to create a 'Block' by many means. It also provides many useful features, like "list to table" and so on</sub>
</p>

<p align="center">
  <a href="https://github.com/any-block/any-block/releases/latest">
    <img src="https://img.shields.io/github/v/release/any-block/any-block?style=flat-square&color=DD2476&label=Version">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/LICENSE-AGPL--3.0-3b82f6?style=flat-square" alt="AGPL-3.0">
  </a>
  <a href="https://github.com/any-block/any-block/releases">
    <img src="https://img.shields.io/github/downloads/any-block/any-block/total?style=flat-square&color=success&label=Github downloads">
  </a>
  <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fscambier.xyz%2Fobsidian-endpoints%2Fany-block.json&style=flat-square">
  <img src="https://img.shields.io/badge/Platform-Obsidian%20%2F%20Vuepress%20%2F%20Vitepress%20%2F%20MarkdownIt%20%2F%20Remark%20%2F%20CodeMirror6-0078D6?style=flat-square">
  <br>
  <a href="./README.zh.md">中文</a> | <a href="./README.md">English</a>
</p>

## What's AnyBlock?

- A module/plugin for parsing and rendering highly versatile Markdown extensions.
  (**Obsidian, CodeMirror, Markdown-it (Vuepress/Vitepress), Remark (Quartz/Docusaurus) Plugin. Online App**)
- Feature: You can flexibility to create a 'Block' by many means. It also provides many useful features, like `list to table` and so on
- Feature (detail): You can select a section by list/heading/table/quote/codeBlock/markdown-it-container(`:::`), and trun into table/tabs/dir/card/column/mindmap/markmap/mermaid/PlantUML/timeLine/jsonChart/nodeTree and more

## Document / More Links

- Related links：**tutorial**、use skill、contribution、secondary development、online use
- [Effects warrior/**Tutorial**](https://lincdocs.github.io/AnyBlock/README.show.html), You can learn how to use it by switching between tabs.
- Online Interaction
  - [Online Interaction/Demo](https://any-block.github.io/any-block/). You can write experiences here and learn usage through templates
  - [Online Interaction (obsidian-web)](http://obsidian.night07.com/) (Due to the size limit of the free CF, images are not supported.)
- [Wiki](https://lincdocs.github.io/AnyBlock/)
- Install and use
  - [Install and use in Obsidian](https://lincdocs.github.io/AnyBlock/docs/en/04.%20InstallAndUse_Obsidian.html)
  - [Install and use in Vuepress/Markdown-it](https://lincdocs.github.io/AnyBlock/docs/en/04.%20InstallAndUse_VuePress.html)
- Alternate site links：When the website link to this article fails, try replacing `linczero.github.io` with `linczero-github-io.pages.dev` in the url
- [A Min-sized version of anyblock](https://github.com/any-block/obsidian-any-block-min), you can download it manually or use the BRAT plugin to download/update the obsidian plugin automatically

## Lightspot

- Syntax free
  - No new syntax、Syntax-free intrusion
  - This also leads to no excessive reliance on plugins. I think a good plugin should not cause - when you have used the plugin for a period of time, leaving it will cause the original content to deform, become unreadable or maintainable
- Extensible
  - Facilitate secondary development
- Flexible and powerful
  - Selector (Flexible)：The selection range is flexible, with six selection methods, making it simple and easy to use
  - Processor (Powerful)：Rich and diverse, powerful in function and highly scalable
- Multi-platform, strong universality
  - It can use: **Obsidian plugin, Markdown-it plugin, Online App, Vuepress plugin**
  - Blogs such as vuepress/vitepress that support markdown-it parsing

## Effects warrior / Grammar

`multiWay table`/`multiCross table`/`Cross table`

![](./docs/assets/list2table3.png)

![](./docs/assets/list2table32.png)

`ListTable`/`TreeTable`/`TreeGrid`

![](./docs/assets/list2lt3.png)

Optimized list

The essence is "listtable" based on the addition of a mock list style

![](./docs/assets/listtable_likelist.png)

Dir Tree

The essence is "listtable" based on the addition of imitation directory style

![](./docs/assets/list2dt3.png)

ASCII Dir Tree

![](./docs/assets/list2astreeH3.png)

WBS (Work Breakdown Structure)

![](./docs/assets/list2pumlWBS3.png)

timeline

![](./docs/assets/list2timeline3.png)

tabs & card 

![](./docs/assets/tabs-and-card3.png)

mermaid flow

![](./docs/assets/list2mermaid3.png)

plantuml mindmap

![](./docs/assets/list2pumlMindmap3.png)

nodes (ab mindmap)

![](./docs/assets/list2node.png)

markmap mindmap

![](./docs/assets/list2markmap3.png)

mermaid mindmap

![](./docs/assets/list2mindmap3.png)

The above only shows **a few of** the processors of the plugin. In fact, it **supports a wide variety of processors and functions**. The processors can be freely combined in series, and in addition to the list selector, it also supports many other selectors such as headings, code blocks, and quote blocks. For more functions, please refer to the more detailed [documentation](https://linczero.github.io/MdNote_Public/%E4%BA%A7%E5%93%81%E6%96%87%E6%A1%A3/AnyBlock/)

## Visual editing - AnyMenu

It is recommended to use together with another plugin [AnyMenu](https://github.com/any-menu/any-menu/) developed by the author of AnyBlock, which can reduce the learning cost and quickly generate templates.

![](./docs/assets/anymenu.png)

## Effects warrior - old

Here are some of the more common processors:
- list2table  (2datatable)
- list2listtable
- list2mermaid  (graph LR)
- list2mindmap  (mermaid v9.3.0 mindmap)
- list2tab
- list2timeline
- title2list + list2somthing

![](./docs/assets/list2table.png)

![](./docs/assets/list2tableT.png)

![](./docs/assets/list2lt.gif)
 
![](./docs/assets/list2tab.gif)
 
![](./docs/assets/list2mermaid.png)

![](./docs/assets/list2mindmap.png)

![](./docs/assets/titleSelector.png)

![](./docs/assets/addTitle.png)

![](./docs/assets/scroll.gif)
 
![](./docs/assets/overfold.png)

![](./docs/assets/flod.gif)

![](./docs/assets/heimu.gif)

![](./docs/assets/userProcessor.png)

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=any-block/any-block&type=Date)](https://star-history.dera.page/#any-block/any-block&Date)
