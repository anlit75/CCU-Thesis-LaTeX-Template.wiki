# 模板資料設定 Editing Thesis Configurations

請先參考[README 文件](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/)完成LaTeX環境建置，並依照下列步驟進行模板資料設定 :

Please first refer to [README](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/) to setup the LaTeX environment, then follow the below steps to edit the thesis configurations:

## 修改個人資料 Editing personal particulars
請修改`ccusetup.tex`中的個人資料，包含姓名、系所、指導教授等資料，如下所示 :

Please modify the personal information in `ccusetup.tex`, including name, department, advisor, etc., as shown below:

```latex
\ccusetup{
    university*   = {National Chung Cheng University},
    university    = {國立中正大學},
    college       = {工學院},
    college*      = {College of Engineering},
    institute     = {電機工程研究所},
    institute*    = {Department of Electrical Engineering}, % 請確認您的科系為Department of xxx或Institute of xxx
    title         = {國立中正大學碩博士畢業論文模版},
    title*        = {National Chung Cheng University (CCU) \\ Thesis/Dissertation Template in \LaTeX},
    author        = {鄭庭安},
    author*       = {Ting-An Cheng},
    advisor       = {余松年},
    advisor*      = {Sung-Nien Yu},
    date          = {一百一十四年~七月},                      % ~ 表示空格 ~ means space
    keywords      = {LaTeX, 中文, 論文, 模板},
    keywords*     = {LaTeX, CJK, Thesis, Template},
}
```

## 修改論文類別格式 Editing thesis type
請修改`main.tex`中的論文類別格式，包含碩/博士、中/英文、字體，如下所示 :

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

## 修改參考文獻格式 Editing bibliography style
請修改`main.tex`中的參考文獻格式，預設使用`IEEEtran`格式，如下所示 :

Please modify the bibliography style in `main.tex`, as shown below. Default is the `IEEEtran` format.

```latex
% 可使用參數 Available styles：abbrv, acm, alpha, apalike, ieeetr, plain, siam, unsrt ...
\bibliographystyle{IEEEtran}     % 參考文獻格式
```
格式參考請見 For more information on bibliography styles please see [BibTeX Style Examples](https://www.overleaf.com/learn/latex/Bibtex_bibliography_styles)。

## 修改版面配置 Edit page setup
> 警告：除非您對LaTeX有一定的經驗，否則除下方說明可更動配置之外，請勿修改其餘配置，否則可能會導致格式錯誤!

> Warning: Unless you have a certain level of experience with LaTeX, do not modify configurations other than those explained below. Otherwise, it may lead to formatting errors!

以下為可更動配置，請視情況修改`ccuthesis.cls`中的版面配置，如下所示 :

The following are configurable settings. Please modify the layout configurations in `ccuthesis.cls` as needed, as shown below:

```latex
% Line 79  [變數: 版面設定]
% Variables: Layouts
%
\newcommand{\ccu@geometry@main}{top=2.54cm, bottom=2.54cm, left=3.17cm, right=3.17cm}
\newcommand{\ccu@geometry@cover}{top=2.54cm, bottom=2.54cm, left=3.17cm, right=3.17cm}

% Line 917 [設定行距]
% Set line spacing
%
\setstretch{1.5}    % 1.5 倍行距
```
