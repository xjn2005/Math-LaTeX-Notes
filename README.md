# 数学 LaTeX 笔记使用说明

## 环境准备

使用 XeLaTeX 编译，并安装 `latexmk`。

需要的 LaTeX 组件：

- `tufte-latex`、`ctex`
- `amsmath`、`amssymb`、`amsthm`、`mathtools`、`bm`
- `needspace`、`silence`、`enumitem`、`tabularx`

需要的字体：

- TeX Gyre Pagella、TeX Gyre Heros
- Noto Serif CJK SC、Noto Sans CJK SC
- AR PL KaitiM GB

如果使用其他字体，修改对应笔记目录中的 `preamble.tex`。

## 编译概率论笔记

在仓库根目录执行：

```bash
cd probability
latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

编译完成后打开当前目录中的 `main.pdf`。配图已包含在 `figures/` 中，无需单独下载。

## 修改笔记

- 修改正文：编辑 `probability/sections/` 中对应的 `.tex` 文件。
- 调整章节顺序：编辑 `probability/main.tex` 中的 `\input`。
- 调整字体和排版：编辑 `probability/preamble.tex`。
- 添加配图：将图片放入 `probability/figures/`，在正文中使用 `\includegraphics` 引用。

修改后重新运行编译命令，目录与交叉引用会自动更新。

## 清理编译文件

在 `probability/` 目录执行以下命令，清理辅助文件并保留 PDF：

```bash
latexmk -c main.tex
```

如需同时删除 PDF，执行：

```bash
latexmk -C main.tex
```

## 许可

[![CC BY-NC-SA 4.0](https://www.heartnn.com/imgs/cc/big/by_nc_sa.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en)
