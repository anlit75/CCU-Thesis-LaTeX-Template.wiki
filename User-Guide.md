# 模板使用說明

請先根據[模板資料設定 ( Information Configs Manual )](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/wiki/Information-Configs-Manual)完成資料設定，並依照下列步驟進行模板使用 :

## 主文件

`main.tex`中所有`\input{./path/to/texfile}`程式皆可自行調整順序，或者透過註釋/刪除來移除不需要的內容。

## 口試審定書

審定書pdf檔案請放置在`./frontpages`資料夾中，並命名為`verification.pdf`，或在`\renderverification`中修改檔名，如下所示 :

```latex
\renderverification{./path/to/pdf}                  % 渲染口試委員審定書（Render Verification Letter）
```

若尚無口試審定書，請將`\renderverification`註解掉，並使用`\makeverification`產生空白的口試審定書，如下所示 :

```latex
% 口試審定 Verification Letter
% \makeverification會生成空白的審定書
% 若有審定書pdf檔案，可用\renderverification{檔案路徑}渲染審定書
% 
\makeverification                                   % 口試委員審定書（Verification Letter）
% \renderverification{frontpages/verification}      % 渲染口試委員審定書（Render Verification Letter）
```

## 浮水印

請至[國立中正大學 碩博士論文系統](https://ndltdcc.ncl.edu.tw/ccu/download.php)下載最新版浮水印，並將浮水印檔案請放置在`./figures`資料夾中，並命名為`watermark.jpg`，或在`\makewatermark`中修改檔名，如下所示 :

```latex
\makewatermark{0.25}{./path/to/watermark}           % 加入浮水印（Watermark）
```

## 內容

根據內容決定撰寫在哪個檔案，`frontpages、sections、backpages`資料夾中的`.tex`檔皆可編輯。

內容中可適當使用`\clearpage`來分頁，其餘LaTeX基礎語法請參考 [LaTeX基礎語法 ( LaTeX Basic Syntax )](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/wiki/LaTeX-Basic-Syntax)。

## 參考文獻

參考文獻請使用BibTeX格式，並將參考文獻檔案( `.bib` )放置在`./backpages`資料夾中，並命名為`references.bib`，或在`\bibliography`中修改檔名，如下所示 :

```latex
\bibliography{./path/to/bib}                        % 參考文獻資料庫（References Database）
```