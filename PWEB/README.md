# Template LaTeX para Relatórios

Um template simples e limpo para relatórios académicos em português.

## Estrutura do Projeto

```
Template/
├── main.tex              # Documento principal
├── references.bib        # Ficheiro de bibliografia
├── acronyms.tex          # Lista de acrónimos
├── chapters/             # Capítulos do documento
│   └── 1-introdução.tex
├── imgs/                 # Imagens
└── README.md
```

## Compilação

Para compilar o documento com bibliografia:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Ou use o **LaTeX Workshop** no VS Code para compilação automática.

---

## Guia Rápido de LaTeX

### Adicionar Capítulos

1. Crie um novo ficheiro em `chapters/`, por exemplo `2-desenvolvimento.tex`:

```latex
\chapter{Desenvolvimento}

\section{Primeira Secção}
Conteúdo aqui...

\subsection{Subsecção}
Mais detalhes...
```

2. Inclua no `main.tex`:

```latex
\include{chapters/2-desenvolvimento}
```

---

### Adicionar Imagens

Coloque as imagens na pasta `imgs/` e use:

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\textwidth]{imgs/nome-da-imagem.png}
    \caption{Legenda da imagem}
    \label{fig:minha-imagem}
\end{figure}
```

Para referenciar: `Ver Figura \ref{fig:minha-imagem}`

---

### Adicionar Tabelas

```latex
\begin{table}[H]
    \centering
    \caption{Legenda da tabela}
    \label{tab:minha-tabela}
    \begin{tabular}{|l|c|r|}
        \hline
        \textbf{Coluna 1} & \textbf{Coluna 2} & \textbf{Coluna 3} \\
        \hline
        Esquerda & Centro & Direita \\
        Dados & Dados & Dados \\
        \hline
    \end{tabular}
\end{table}
```

---

### Adicionar Bibliografia

1. Adicione entradas ao ficheiro `references.bib`:

```bibtex
@book{silva2024,
    author    = {João Silva},
    title     = {Introdução à Programação},
    publisher = {Editora X},
    year      = {2024},
}

@online{docs2024,
    author  = {Organização},
    title   = {Documentação Oficial},
    url     = {https://docs.exemplo.com},
    urldate = {2024-12-31},
    year    = {2024},
}
```

2. Cite no texto:

```latex
Segundo \cite{silva2024}, a programação é fundamental...
Para mais informações, consulte a documentação \cite{docs2024}.
```

A bibliografia é gerada automaticamente no final do documento.

---

### Adicionar Acrónimos

1. Descomente a linha no `main.tex`:

```latex
\include{acronyms}
```

2. Adicione acrónimos em `acronyms.tex`:

```latex
\acro{HTML}{HyperText Markup Language}
\acro{CSS}{Cascading Style Sheets}
```

3. Use no texto:

```latex
O \ac{HTML} é uma linguagem de marcação.   % Primeira vez: HTML (HyperText Markup Language)
O \ac{HTML} define a estrutura.             % Vezes seguintes: HTML
```

---

### Adicionar Código

```latex
\begin{lstlisting}[language=Python, caption={Exemplo de código Python}]
def hello():
    print("Hello, World!")
    
hello()
\end{lstlisting}
```

Linguagens disponíveis: `Python`, `Java`, `C`, `C++`, `bash`, `HTML`, `SQL`, etc.

---

### Listas

**Lista com marcadores:**
```latex
\begin{itemize}
    \item Primeiro item
    \item Segundo item
    \item Terceiro item
\end{itemize}
```

**Lista numerada:**
```latex
\begin{enumerate}
    \item Primeiro passo
    \item Segundo passo
    \item Terceiro passo
\end{enumerate}
```

---

### Equações Matemáticas

**Inline:** `$E = mc^2$` → $E = mc^2$

**Em bloco:**
```latex
\begin{equation}
    f(x) = \int_{-\infty}^{\infty} e^{-x^2} dx
    \label{eq:integral}
\end{equation}
```

---

### Referências Cruzadas

```latex
\label{sec:introducao}     % Criar label
\ref{sec:introducao}       % Referenciar secção
\pageref{sec:introducao}   % Número da página
```

---

## Dicas

- Use `\textbf{texto}` para **negrito**
- Use `\textit{texto}` para *itálico*
- Use `\texttt{texto}` para `código inline`
- Use `\\` ou linha vazia para nova linha/parágrafo
- Use `\newpage` para forçar nova página
- Use `%` para comentários

---

## Extensões VS Code Recomendadas

- **LaTeX Workshop** - Compilação e preview
- **LTeX** - Corretor ortográfico para LaTeX
