# 📄 CV em LaTeX

Template de currículo em LaTeX modular, organizado por seções e macros reutilizáveis. Compilado com **XeLaTeX**.

---

## 🗂️ Estrutura do projeto

```
cv-latex/
├── sections/
│   ├── main.tex                  # Arquivo principal — ponto de entrada
│   ├── conteudo/                 # O que você edita: seus dados reais
│   │   ├── capa.tex              # Nome, cidade, contatos, links
│   │   ├── resumo.tex            # Resumo profissional
│   │   ├── habilidades.tex       # Habilidades técnicas e idiomas
│   │   ├── educacao.tex          # Formação acadêmica
│   │   ├── projetos.tex          # Projetos
│   │   ├── competicoes.tex       # Competições e colocações
│   │   └── experiencia.tex       # Experiências extracurriculares
│   └── macros/                   # Comandos LaTeX reutilizáveis (não edite)
│       ├── macroinfos.tex        # Macro da capa (\info)
│       ├── macroeducation.tex    # Macro de formação (\education)
│       ├── macroprojeto.tex      # Macro de projeto (\projeto)
│       ├── macrocolocacao.tex    # Macro de competição (\colocacao)
│       └── macroexperiencia.tex  # Macro de experiência (\experiencia)
└── output/                       # PDF gerado (ignorado pelo git)
```

---

## ⚙️ Dependências

Antes de compilar, certifique-se de ter instalado:

- **TeX Live** (Linux/macOS) ou **MiKTeX** (Windows) — com suporte a XeLaTeX
- **Fonte Droid Serif** — instalada no sistema operacional
  - Linux: `sudo apt install fonts-droid-fallback` ou baixe manualmente
  - macOS/Windows: baixe em [Google Fonts](https://fonts.google.com/specimen/Droid+Serif) e instale
- **VS Code** + extensão [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) (recomendado)

---

## 🚀 Como compilar

### Via VS Code (recomendado)
O repositório já inclui `.vscode/settings.json` configurado com XeLaTeX.
Basta abrir `sections/main.tex` e usar o botão de compilar da extensão LaTeX Workshop, ou pressionar `Ctrl+Alt+B`.

### Via terminal
```bash
cd sections
xelatex main.tex
```

O PDF será gerado como `sections/main.pdf`.

---

## ✏️ Como preencher o currículo

Edite apenas os arquivos dentro de `sections/conteudo/`. Cada arquivo corresponde a uma seção do CV.

### `capa.tex` — Informações de contato
```latex
\info{Seu Nome Completo}
{Cidade, Estado}
{(XX) 9XXXX-XXXX}
{email@exemplo.com}
{https://linkedin.com/in/username}
{linkedin.com/in/username}
{https://github.com/username}
{github.com/username}
```

### `educacao.tex` — Formação
```latex
\education{Nome da Instituição}
{Bacharelado em Engenharia de Computação}
{2021}
{2025}
{Algoritmos, Estruturas de Dados, Cálculo, Física}
```
Para adicionar mais de uma formação, repita o comando `\education`.

### `projetos.tex` — Projetos
```latex
\projeto{Nome do Projeto}{Jan 2024}{Dez 2024}

Breve descrição do projeto.

\begin{itemize}[leftmargin=*, itemsep=0.2em]
    \item Tecnologia ou contribuição 1;
    \item Tecnologia ou contribuição 2;
\end{itemize}
```

### `competicoes.tex` — Competições
```latex
\colocacao{Nome da Competição}{Área}{1º lugar}{2024}
```

### `experiencia.tex` — Extracurriculares
```latex
\experiencia{Cargo}{Organização}{Detalhe adicional}{Jan 2023}{Dez 2023}

Descrição da atividade.
```

---

## 🎨 Personalização

As principais configurações visuais ficam no topo de `main.tex`:

| O que mudar | Onde |
|---|---|
| Fonte principal | `\setmainfont{Droid Serif}` |
| Cor dos destaques | `\definecolor{Blue}{RGB}{53,82,100}` |
| Margens da página | Bloco `\usepackage[a4paper, ...]` |
| Tamanho base da fonte | `\documentclass[11pt,...]` |
