![Resume cover](cover.png)

# LaTeX Resume — Pedro Augusto Hackner Bittencourt

> Versão em português: [Curriculo_Pedro_LaTeX](https://github.com/PedroAHB/Curriculo_Pedro_LaTeX)

This repository contains my professional resume, written in **LaTeX** with the **moderncv** class (*classic* theme), edited in Overleaf and versioned on GitHub. It is also ready to be compiled locally with distributions such as TeX Live or MiKTeX.

## Contents

- Main file: `main.tex`
- Structure based on **moderncv**
- Resume sections:
  - Professional summary
  - Education
  - Professional experience
  - Technical skills
  - Courses and certifications
  - Projects
  - Extracurricular activities and events
  - Languages

## File structure

```
Curriculum_Pedro_Latex/
├── main.tex        # Main document
├── cover.png       # Cover image
└── README.md
```

## Prerequisites

Before you start, make sure you have the following tools installed in your environment:

- [Git](https://git-scm.com/) (to clone the repository).
- A LaTeX distribution, such as [TeX Live](https://tug.org/texlive/) (Linux/Windows), [MiKTeX](https://miktex.org/) (Windows/macOS/Linux), or [MacTeX](https://tug.org/mactex/) (macOS).

*Full TeX Live and MacTeX installations already include every package used, and MiKTeX downloads them automatically. On minimal installations such as TinyTeX, install any that are missing; the main one is `moderncv` (`tlmgr install moderncv`).*

## How to clone the repository

To get a local copy of this project, open your terminal and run the following command:

```bash
git clone https://github.com/PedroAHB/Curriculum_Pedro_Latex.git
```

## How to compile

After cloning the repository, navigate to the project folder and run the compile command:

```bash
# Navigate to the cloned directory
cd Curriculum_Pedro_Latex

# Compile the document and generate the PDF file
pdflatex main.tex
```

*Technical note: In LaTeX projects, it is occasionally necessary to run the `pdflatex main.tex` command twice in a row on the first compilation to ensure that the layout and internal metadata of the moderncv class are perfectly aligned.*

## Use of this repository

This is a personal project and reflects my individual resume. If you wish to use it as a base for your own resume, you will need to replace all personal, contact, and experience information in `main.tex`.
