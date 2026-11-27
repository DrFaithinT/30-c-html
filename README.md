# 30 天 C 语言交互式学习指南

一个零依赖、单文件运行的 C 语言入门与期末复习交互式 Web 应用，面向大学《C 语言程序设计》课程学习与自测。无需配置本地环境或后端服务，下载单个 HTML 文件用浏览器打开即可使用，也支持通过 GitHub Pages 在线访问。

> 在线体验：[https://drfaithint.github.io/30-c-html/](https://drfaithint.github.io/30-c-html/)

## 核心功能

- **30 天学习路线图 & 每日精讲**：按天拆解 120 个核心知识点（支持展开精讲与速记口诀），自动记录学习进度与上次停留页面。
- **内置浏览器端 C 语言解释器（`runMiniC`）**：
  - 无需安装编译器，浏览器内直接编写并运行 C 代码，实时查看 `stdout` 输出与变量内存快照。
  - 支持自定义函数、递归、`static`、指针运算、一维/二维数组、`<string.h>`、`struct`/`typedef`/`enum`/链表、`malloc`/`free`、带参宏，以及完整 `printf`/`scanf` 格式符与 `fgets` 标准输入（`stdin`）。
  - 类 IDE 编辑器：实时语法高亮、缩进与撤销栈保护、`Ctrl+Enter` 运行、动态智能联想补全（`Tab` 确认，`Enter` 取消联想）。
- **可视化实验模块**：包含指针与内存、数组排序与二分查找、函数调用栈与 `static`、链表与文件流、自由 C 代码演练场。
- **536 题全题库与智能组卷**：
  - **400 道客观选择题** + **100 道内置 Mini-OJ 编码题**（含防打表三层校验与隐式变量变异测试）+ **36 道读程与综合大题**。
  - 支持分章刷题、可暂停计时模拟考、吸顶可折叠答题卡、A4 空白卷/答案卷双版打印与导出，以及学情分析导出 Markdown（便于发给 AI 做针对性复盘）。
  - 编码题提供分步骤进度诊断（「你已经做到 / 下面还需要」）及一键生成结构化提问词。
- **全 12 章配套教材 & 8 张随身速查卡**：覆盖数据类型、格式说明符与 I/O 易错点、34 种运算符详解、流程控制、函数、数组、指针、字符串、预处理、结构体与链表、文件操作。
- **浅色 / 暗色模式切换**：全站适配，本地 `localStorage` 持久化偏好与刷题记录。

## 快速开始

### 本地直接使用

1. 克隆本仓库：
   ```bash
   git clone [https://github.com/DrFaithinT/30-c-html.git](https://github.com/DrFaithinT/30-c-html.git)
   ```
2. 双击打开目录中的 `index.html`（若保留原文件名则打开 `c_lang_30day_guide.html`，推荐使用 Chrome / Edge / Firefox）。

### 部署到 GitHub Pages

1. 将 `c_lang_30day_guide.html` 重命名为 `index.html` 放在仓库根目录。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment → Source** 中选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，点击 **Save**。
4. 等待 1~2 分钟，即可通过 [https://drfaithint.github.io/30-c-html/](https://drfaithint.github.io/30-c-html/) 在线访问。

## 项目结构

```text
30-c-html/
├── index.html       # 便捷跳转页
├── 30-c.html        # 单文件完整应用
└── README.md
```

## 说明与限制

- 内置 `runMiniC` 解释器面向教学、教材例题与基础算法练习，涵盖大学 C 语言课程绝大多数语法；涉及操作系统底层 API、多文件链接或完整标准库特性时，建议配合 GCC / MinGW 或 Visual Studio 使用。
- 学习进度、错题记录与主题偏好均保存在浏览器本地 `localStorage` 中，清除浏览器缓存会重置本地记录。
- Designed by drfaithint@gmail.com

## License

MIT
