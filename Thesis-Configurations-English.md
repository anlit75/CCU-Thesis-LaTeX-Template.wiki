# Editing Thesis Configurations
Please first refer to [README](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/blob/master/README_English.md) to setup the LaTeX environment, then follow the below steps to edit the thesis configurations:

## Editing personal particulars
Please modify the personal information in `ccusetup.tex`, including name, department, advisor, etc., as shown below:

```latex
\ccusetup{
    university*   = {National Chung Cheng University},
    university    = {國立中正大學},
    college       = {工學院},
    college*      = {College of Engineering},
    institute     = {電機工程研究所},
    institute*    = {Department of Electrical Engineering},     % Please confirm that your department is Department of xxx or Institute of xxx
    title         = {國立中正大學碩博士畢業論文模版},
    title*        = {National Chung Cheng University (CCU) \\ Thesis/Dissertation Template in \LaTeX},
    author        = {鄭庭安},
    author*       = {Ting-An Cheng},
    advisor       = {余松年},
    advisor*      = {Sung-Nien Yu},
    date          = {一百一十四年~七月},                          % ~ means space
    keywords      = {LaTeX, 中文, 論文, 模板},
    keywords*     = {LaTeX, CJK, Thesis, Template},
}
```

## Editing thesis type
Please modify the thesis type in `main.tex`, including Master's/Ph.D., Chinese/English, and font, as shown below:

```latex
\documentclass[
    twoside,
    openright,
    degree    = master,          % degree   = master  | doctor
    language  = chinese,         % language = chinese | english
    fontset   = template,        % fontset  = default | template
]{ccuthesis}
```

## Editing bibliography style
Please modify the bibliography style in `main.tex`, as shown below. Default is the `IEEEtran` format.

```latex
% Available styles：abbrv, acm, alpha, apalike, ieeetr, plain, siam, unsrt ...
\bibliographystyle{IEEEtran}     % bibliography styles
```
For more information on bibliography styles please see [BibTeX Style Examples](https://www.overleaf.com/learn/latex/Bibtex_bibliography_styles)。

## Editing page setup
> Warning: Unless you have a certain level of experience with LaTeX, do not modify configurations other than those explained below. Otherwise, it may lead to formatting errors!

The following are configurable settings. Please modify the layout configurations in `ccuthesis.cls` as needed, as shown below:

```latex
% Line 79  [Variables: Layouts]
%
\newcommand{\ccu@geometry@main}{top=2.54cm, bottom=2.54cm, left=3.17cm, right=3.17cm}
\newcommand{\ccu@geometry@cover}{top=2.54cm, bottom=2.54cm, left=3.17cm, right=3.17cm}

% Line 917 [Set line spacing]
%
\setstretch{1.5}    % 1.5 line spacing
```
