# Instruções para Preencher o Relatório

O ambiente de desenvolvimento está pronto! Aqui tens o guia do que precisas de preencher e onde.

## 1. Configuração Inicial (`main.tex`)
No ficheiro `main.tex`, altera as linhas 21 e 22:
- `\newcommand{\titulotrabalho}{O Teu Título}`
- `\newcommand{\autorestrabalho}{O Teu Nome}`

## 2. Capa (`Inicio/capa.pdf`)
A capa é um ficheiro PDF externo.
1. Abre o ficheiro original em Word: `Inicio/capa.docx`.
2. Edita com os teus dados (Nome, Título, Empresa, Orientadores, etc.).
3. Guarda/Exporta como **PDF** com o nome `capa.pdf`.
4. Substitui o ficheiro `Inicio/capa.pdf` existente pelo teu novo PDF.

## 3. Elementos Pré-Textuais
Edita os seguintes ficheiros na pasta `Inicio/`:
- **`resumo.tex`**: O resumo em Português.
- **`abstract.tex`**: O resumo em Inglês.
- **`agradecimentos.tex`**: Se quiseres agradecer a alguém.
- **`dedicatoria.tex`**: (Opcional) Dedicatória.
- **`lista_abreviaturas.tex`**: Adiciona as tuas siglas.

## 4. Conteúdo do Relatório
Os capítulos estão na pasta `Capitulos/`. Podes adicionar novos ficheiros e incluí-los no `main.tex` com `\input{Capitulos/novo_ficheiro}`.

## 5. Bibliografia
Adiciona as tuas referências no ficheiro `bibliografia.bib`. O template está configurado para usar o formato IEEE.

## Como Compilar
- **VS Code**: Com a extensão instalada, basta guardar qualquer ficheiro `.tex` (Ctrl+S) e o PDF será gerado automaticamente.
- **Terminal**: Executa `latexmk -pdf main.tex`.
