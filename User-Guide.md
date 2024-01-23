# 模板使用說明 User Guide

請先根據[模板資料設定 ( Information Configs Manual )](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/wiki/Information-Configs-Manual)完成資料設定，並依照下列步驟進行模板使用 :

Please first complete the thesis configurations according to [Editing Thesis Configurations](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/wiki/Information-Configs-Manual), then follow the steps below for template usage:

## 主文件 `main.tex`

`main.tex`中所有`\input{./path/to/texfile}`程式皆可自行調整順序，或者透過註釋/刪除來移除不需要的內容。

All `\input{./path/to/texfile}` commands in `main.tex` can be reordered, or removed through commenting or deletion.

## 口試審定書 Oral defense verification letter

審定書pdf檔案請放置在`./frontpages`資料夾中，並命名為`verification.pdf`，或在`\renderverification`中修改檔名，如下所示 :

Please place the approved oral defense verification letter in PDF format in the `./frontpages` folder and name it `verification.pdf`. Alternatively, modify the filename in \renderverification as shown below:

```latex
\renderverification{./path/to/pdf}                  % 渲染口試委員審定書（Render Verification Letter）
```

若尚無口試審定書，請將`\renderverification`註解掉，並使用`\makeverification`產生空白的口試審定書，如下所示 :

If there is no verification letter yet, comment out `\renderverification` and use `\makeverification` to generate a blank verification letter, as shown below:

```latex
\makeverification                                   % 口試委員審定書（Verification Letter）
% \renderverification{frontpages/verification}      % 渲染口試委員審定書（Render Verification Letter）
```

## 浮水印 Watermark

請至[國立中正大學 碩博士論文系統](https://ndltdcc.ncl.edu.tw/ccu/download.php)下載最新版浮水印，並將浮水印檔案請放置在`./figures`資料夾中，並命名為`watermark.jpg`，或在`\makewatermark`中修改檔名，如下所示 :

Please download the latest version of the watermark from [National Chung Cheng University Thesis System](https://ndltdcc.ncl.edu.tw/ccu/download.php) and place the watermark file in the `./figures` folder, naming it `watermark.jpg`. Alternatively, modify the filename in `\makewatermark` as shown below:

```latex
\makewatermark{0.25}{./path/to/watermark}           % 加入浮水印（Watermark）
```

## 內容 Thesis main text

根據內容決定撰寫在哪個檔案，`frontpages、sections、backpages`資料夾中的`.tex`檔皆可編輯。

Please write the various parts of the thesis in the different secions `.tex` documents as provided in the `frontpages、sections、backpages` folders.

內容中可適當使用`\clearpage`來分頁，其餘LaTeX基礎語法請參考 [LaTeX基礎語法 ( LaTeX Basic Syntax )](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/wiki/LaTeX-Basic-Syntax)。

You can use `\clearpage` appropriately in the content to force a page break. For other LaTeX basic syntax, please refer to [LaTeX Basic Syntax](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/wiki/LaTeX-Basic-Syntax).

## 參考文獻 Bibliography

參考文獻請使用BibTeX格式，並將參考文獻檔案( `.bib` )放置在`./backpages`資料夾中，並命名為`references.bib`，或在`\bibliography`中修改檔名，如下所示 :

Please use the BibTeX format for references, and place the reference file (`.bib`) in the `./backpages` folder, naming it `references.bib`. Alternatively, modify the filename in `\bibliography` as shown below:

```latex
\bibliography{./path/to/bib}                        % 參考文獻資料庫（References Database）
```

推薦使用免費的 [Zotero](https://www.zotero.org/) 文獻管理工具，同時安裝 [Better BibTex for Zotero](https://retorque.re/zotero-better-bibtex/)，將文獻整理至資料夾中並將資料夾以 Better BibTex 格式匯出成 `references.bib` 檔，並勾選 **保持更新**。如此只要在Zotero中新增文獻便會自動更新`reference.bib`，使文獻能在LaTeX中被引用。

We recommend using the free [Zotero](https://www.zotero.org/) reference management tool with [Better BibTeX for Zotero](https://retorque.re/zotero-better-bibtex/) installed. Organize your references into folders and export the folder in Better BibTeX format as a `references.bib` file, with the **Keep updated** option selected. This way, whenever a new reference is added in Zotero, the `references.bib` file will automatically update, allowing the reference to be cited in LaTeX.