## LaTeX基礎語法 LaTeX Basic Syntex
以下為LaTeX基礎語法，若需要更完整的教學，可參考 [Overleaf LaTeX Basics](https://www.overleaf.com/learn/latex/) 或在 [sections/*.tex](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/tree/master/sections) 中參考其中範例。

The following is basic LaTeX syntax. For more comprehensive tutorials, you can refer to [Overleaf LaTeX Basics](https://www.overleaf.com/learn/latex/) or check the examples in [sections/*.tex](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/tree/master/sections).

### 標題 Section titles
```latex
% 編號標題 Numbered titles
\section{大標題}                 % 大標題
\subsection{小標題}              % 小標題
\subsubsection{小小標題}         % 小小標題

% 無編號標題 Unnumbered titles
\section*{無編號大標題}          % 無編號大標題
\subsection*{無編號小標題}       % 無編號小標題
\subsubsection*{無編號小小標題}  % 無編號小小標題
```

### 字體 Fonts
```latex
粗體 Bold          : \textbf{粗體字}
斜體 Italic        : \textit{斜體字}
粗斜體 Bold Italic : \textbf{\textit{粗斜體字}}
底線 Underline     : \underline{底線字}
```

### 列點項目 Lists
```latex
\begin{itemize}   % unnumbered list
    \item 個別項目1
    \item 個別項目2
\end{itemize}

\begin{enumerate}   % numbered list
    \item 清單編號1
    \item 清單編號2
\end{enumerate}
```

### 插入圖片 Insert figure
```latex
% 圖片標題在下方
引用圖片 : \ref{figure:figname}

Reference a figure using : \ref{figure:figname}

\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.5\textwidth]{./path/to/figure}
    \caption{圖片標題}
    \label{figure:figname}
\end{figure}
```

### 插入表格 Insert table
```latex
% 表格標題在上方
引用表格 : \ref{table:tabname}

Reference a table using : \ref{table:tabname}

\begin{table}[htbp]
    \centering
    \caption{表格標題}
    \label{table:tabname}
    \begin{tabular}{|c|c|c|}  %  'c'entered columns with vertical lines
        \hline
        1 & 2 & 3 \\
        \hline
        4 & 5 & 6 \\
        \hline
    \end{tabular}
\end{table}
```
可使用 [LaTeX 表格生成器](https://tableconvert.com/zh-tw/latex-generator)來快速產生表格。

You can also use the [LaTeX Table Generator](https://tableconvert.com/zh-tw/latex-generator) to quickly generate tables.

### 插入數學公式 Insert equations
```LaTeX
% 公式標題在右方
引用公式 : \ref{equation:eqname}

Reference an equation using : \ref{equation:eqname}

\begin{equation}
    \label{equation:eqname}
    \begin{aligned}
        \mathbf{X} &= \mathbf{U} \mathbf{\Sigma} \mathbf{V}^T
    \end{aligned}
\end{equation}
```

### 插入演算法 Insert algorithm
```LaTeX
% 演算法標題在上方
引用演算法 : \ref{algorithm:algoname}

Reference an algorithm using : \ref{algorithm:algoname}

\begin{algorithm}[htbp]
    \caption{演算法標題}
    \label{algorithm:algoname}
    \begin{algorithmic}[1]
        \Require $n \geq 0$
        \Ensure $y = x^n$
        \State $y \leftarrow 1$
        \State $X \leftarrow x$
        \State $N \leftarrow n$
        \While{$N \neq 0$}
            \If{$N$ is even}
                \State $X \leftarrow X \times X$
                \State $N \leftarrow N / 2$
            \Else[$N$ is odd]
                \State $y \leftarrow y \times X$
                \State $N \leftarrow N - 1$
            \EndIf
        \EndWhile
    \end{algorithmic}
\end{algorithm}
```

### 論文引用 Citing papers
```LaTeX
引用論文 : \cite{paper1}, \cite{paper2, paper3}
```