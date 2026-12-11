# 上海财经大学预答辩 Beamer 幻灯片

基于提供的 `SUFE_Beamer_Template.zip`，按论文《面向未见物体的机器人触觉感知少样本适应研究》预答辩初稿制作。汇报人：穆京。成稿共 17 页，见 [`defense.pdf`](defense.pdf)。十分钟逐页答辩稿见 [`defense_script_10min.md`](defense_script_10min.md)。

## 使用

- 主文件：`defense.tex`；编译器：XeLaTeX。
- 本机可运行 `tectonic -X compile defense.tex --outdir build`，再将 `build/defense.pdf` 复制到根目录。
- 仓库包含 GitHub Actions 自动编译配置；每次推送后可在 Actions 页面下载自动生成的 PDF。

`SUFE.sty` 与 `pic/sufe.png` 来自提供的 Beamer 模板。`fig/` 中的图来自论文工程。论文初稿中导师等信息仍为占位符，封面只填写已确认的汇报人姓名。


