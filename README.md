# 数学建模 Memo / Letter 模板

这是一个面向数学建模竞赛和数学建模论文的匿名化英文 LaTeX Memo / Letter 模板，适合制作正式备忘录、战略建议函、项目说明信和决策摘要。

## 版式预览

<p align="center">
  <img src="./assets/demo/memo-preview-01.png" alt="数学建模 Memo / Letter 版式预览一" width="48%">
  <img src="./assets/demo/memo-preview-02.png" alt="数学建模 Memo / Letter 版式预览二" width="48%">
</p>

## 编译方法

在 `template/` 目录中使用 XeLaTeX 编译任意版式：

```bash
xelatex -interaction=nonstopmode -halt-on-error memo.tex
xelatex -interaction=nonstopmode -halt-on-error memo-light-frame.tex
xelatex -interaction=nonstopmode -halt-on-error memo-dual-column.tex
```


## 演示版式

| 源文件 | 演示 PDF | 版式说明 |
| --- | --- | --- |
| `template/memo.tex` | `examples/demo.pdf` | 星空全页背景，白色正文 |
| `template/memo-light-frame.tex` | `examples/demo-light-frame.pdf` | 浅色边框背景，深色编辑风格正文 |
| `template/memo-dual-column.tex` | `examples/demo-dual-column.pdf` | 双栏决策摘要布局 |
