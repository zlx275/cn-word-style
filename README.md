# cn-word-style

**中文科研 Word 排版技能 · A Codex skill for Chinese academic documents**

[下载 ZIP · Download ZIP](https://raw.githubusercontent.com/zlx275/cn-word-style/main/cn-word-style.zip) · [中文](#中文) · [English](#english) · [输入示例 · Sample input](#example)

## 中文

把笔记、纯文本或 Markdown 转成可编辑的 Word 文档。适合整理实验记录、撰写方法说明，或把已有的计算结果排成论文三线表。

### 默认排版

| 内容 | Word 中的效果 |
| --- | --- |
| 正文 | A4 单栏，中文宋体，英文和数字 Times New Roman，小四（12 磅），1.5 倍行距，首行缩进 2 字符 |
| 标题 | 总标题居中加粗，章节标题左对齐加粗。用普通段落直接排版，避免标题旁出现黑色分页标记 |
| 表格 | 原生三线表，表题在上，五号（10.5 磅），无竖线和底纹，跨页重复表头 |
| 公式 | 支持常用行内和独立 LaTeX 公式，转换为可继续编辑的 Word 公式，字体为 Cambria Math |

### 安装

1. 下载上方的 **cn-word-style.zip**，解压后将整个 `cn-word-style` 文件夹放进 `~/.codex/skills/`。如果自定义了 `CODEX_HOME`，请使用该目录下的 `skills/`。
2. 确认文件路径为 `~/.codex/skills/cn-word-style/SKILL.md`，并保留同级的 `assets/`、`scripts/` 和 `agents/`。如果已经有同名文件夹，更新前先备份。
3. 在 Codex 使用的 Python 3.9+ 环境中安装依赖。已有依赖可跳过这一步。

```bash
python3 -m pip install python-docx lxml
```

打开新的 Codex 对话，输入 `$cn-word-style` 选择技能。若列表尚未更新，重启 Codex 后再试。

### 在 Codex 中使用

把下方[示例](#example)保存为 `grid.md` 并附到对话中，也可以直接粘贴自己的原稿。

> 请用 `$cn-word-style` 把 grid.md 转成 grid.docx。保留原文和数值，把表格排成论文三线表。使用 `--keep-spaces` 保留表号后的空格。

包含公式的文档也可以直接描述。

> 请用 `$cn-word-style` 生成一份 Word。标题为“网格点数”，正文为“每轴取 n 个点，二维网格共有 `$N=n^2$` 个点。”请保留可编辑的公式。

**公式依赖**　快速转换 LaTeX 还需要 Node.js、KaTeX 和 Word 的 `mathml2omml.xsl`。当前脚本按 macOS 的 Word 安装路径查找转换器，并尝试使用 VS Code 自带的 KaTeX。也可将 `KATEX_MODULE` 设为本地 KaTeX 模块的绝对路径。只转文字和表格时无需这些组件。

快速转换会检查文档结构。需要核对分页、图片或复杂公式时，请在指令中加上“请逐页检查排版”。具体字号和页边距以学校或期刊要求为准。

## English

Turn plain text or Markdown into an editable Word document. Use the skill for lab notes, methods sections, and research reports that combine Chinese prose, equations, and data tables.

### Default formatting

| Element | Word output |
| --- | --- |
| Body | Single-column A4, 12 pt SimSun for Chinese, Times New Roman for Latin text and numbers, 1.5 line spacing, two-character first-line indent |
| Headings | Bold, centered title and left-aligned section headings. Direct formatting on ordinary paragraphs avoids black pagination markers beside headings |
| Tables | Editable three-line tables with a caption above, 10.5 pt text, repeating headers, no vertical rules or shading |
| Equations | Common inline and display LaTeX expressions converted to native Word equations in Cambria Math |

### Installation

1. Download **cn-word-style.zip** above. Extract it and place the entire `cn-word-style` folder in `~/.codex/skills/`. If you set `CODEX_HOME`, use the `skills/` folder there.
2. Check that `~/.codex/skills/cn-word-style/SKILL.md` sits alongside `assets/`, `scripts/`, and `agents/`. Back up any previous installation before replacing it.
3. Install the dependencies in the Python 3.9+ environment that Codex uses. Skip this step if both packages are already installed.

```bash
python3 -m pip install python-docx lxml
```

Start a new Codex chat and type `$cn-word-style` to select the skill. If it does not appear, restart Codex.

### Using the skill in Codex

Save the [sample input](#example) as `grid.md` and attach it to the chat, or paste your own draft.

> Use `$cn-word-style` to convert grid.md into grid.docx. Preserve the text and numbers, format the data as a three-line table, and use `--keep-spaces` to keep the space after the table number.

For a document with an equation, try this prompt.

> Use `$cn-word-style` to create a Word document titled “Grid size”. Write “A square grid with n points per axis contains `$N=n^2$` points.” Keep the equation editable.

**Equation support** requires Node.js, KaTeX, and Word’s `mathml2omml.xsl` for automatic LaTeX conversion. The script expects Word for macOS and looks for the KaTeX module bundled with VS Code. Set `KATEX_MODULE` to the absolute path of a local KaTeX module if needed. For text and tables, the Python dependencies are enough.

The converter checks document structure. Ask Codex for a page-by-page review to check page breaks, images, or complex equations. Adjust the defaults to match your institution’s or journal’s guidelines.

## Example

将以下内容以 UTF-8 编码保存为 `grid.md`。这个示例只需 Python 依赖。<br>
Save the following text as `grid.md` in UTF-8. This example only needs the Python dependencies.

```markdown
# 二维网格取点

## 一、网格规模

每轴取点数从5增加到9时，二维网格的总点数从25增加到81。

表1 两种网格的点数
| 方案 | 每轴点数 | 总点数 |
| --- | --- | --- |
| 原始网格 | 5 | 25 |
| 加密网格 | 9 | 81 |
```

### 命令行运行 · Command line

也可在 `grid.md` 所在目录执行以下命令。请使用尚不存在的输出文件名。示例用 `--keep-spaces` 保留“表1”后的半角空格，以便识别表题。<br>
Alternatively, run this command from the folder containing `grid.md`. Choose a new output filename. The `--keep-spaces` flag preserves the space after `表1` so the converter recognizes the caption.

```bash
python3 -B "${CODEX_HOME:-$HOME/.codex}/skills/cn-word-style/scripts/quick_word.py" grid.md grid.docx --keep-spaces
```

**预期结果 · Expected output**<br>
`grid.docx` 中有一个居中标题、一个章节标题、一段正文和一张带表题的可编辑三线表。<br>
`grid.docx` contains a centered title, a section heading, a paragraph, and an editable three-line table with a caption.
