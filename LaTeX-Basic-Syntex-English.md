## LaTeX Basic Syntex
The following is basic LaTeX syntax. For more comprehensive tutorials, you can refer to [Overleaf LaTeX Basics](https://www.overleaf.com/learn/latex/) or check the examples in [sections/*.tex](https://github.com/anlit75/CCU-Thesis-LaTeX-Template/tree/master/sections).

### Section Titles
```latex
% Numbered titles
\section{big title}                       % big title
\subsection{little title}                 % little title
\subsubsection{tiny title}                % tiny title

% Unnumbered titles
\section*{unnumbered big title}           % unnumbered big title
\subsection*{unnumbered little title}     % unnumbered little title
\subsubsection*{unnumbered tiny title}    % unnumbered tiny title
```

### Fonts
```latex
Bold          : \textbf{Bold}
Italic        : \textit{Italic}
Bold Italic   : \textbf{\textit{Bold Italic}}
Underline     : \underline{Underline}
```

### Lists
```latex
\begin{itemize}     % unnumbered list
    \item unnumbered list 1
    \item unnumbered list 2
\end{itemize}

\begin{enumerate}   % numbered list
    \item numbered list 1
    \item numbered list 2
\end{enumerate}
```

### Insert Figure
```latex
% Caption below the figure
Reference a figure using : \ref{figure:figname}

\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.5\textwidth]{./path/to/figure}
    \caption{figure title}
    \label{figure:figname}
\end{figure}
```

### Insert Table
```latex
% Caption above the table
Reference a table using : \ref{table:tabname}

\begin{table}[htbp]
    \centering
    \caption{table title}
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
You can also use the [LaTeX Table Generator](https://tableconvert.com/zh-tw/latex-generator) to quickly generate tables.

### Insert Equations
```LaTeX
% Caption right of the formula
Reference an equation using : \ref{equation:eqname}

\begin{equation}
    \label{equation:eqname}
    \begin{aligned}
        \mathbf{X} &= \mathbf{U} \mathbf{\Sigma} \mathbf{V}^T
    \end{aligned}
\end{equation}
```

### Insert Algorithm
```LaTeX
% Caption above the algorithm
Reference an algorithm using : \ref{algorithm:algoname}

\begin{algorithm}[htbp]
    \caption{algorithm title}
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

### Citing Papers
```LaTeX
Citing papers : \cite{paper1}, \cite{paper2, paper3}
```