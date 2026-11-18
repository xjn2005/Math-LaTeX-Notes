# 使用方法

## 环境准备

安装 XeLaTeX、latexmk 和以下 LaTeX 组件：

- `tufte-latex`、`ctex`
- `amsmath`、`amssymb`、`amsthm`、`mathtools`、`bm`
- `needspace`、`silence`、`enumitem`、`tabularx`

安装以下字体，或在 `preamble.tex` 中替换为本机字体：

- TeX Gyre Pagella、TeX Gyre Heros
- Noto Serif CJK SC、Noto Sans CJK SC
- AR PL KaitiM GB

## 编译与查看

在本目录执行：

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

打开生成的 `main.pdf`。配图已包含在 `figures/` 中，编译不需要联网。

## 修改内容

编辑 `sections/` 中对应章节的 `.tex` 文件。章节顺序在 `main.tex` 中调整，字体和环境样式在 `preamble.tex` 中调整。修改后重新编译即可。

## 清理辅助文件

```bash
latexmk -c main.tex
```

此命令保留 PDF。需要同时删除 PDF 时，使用：

```bash
latexmk -C main.tex
```
