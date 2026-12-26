# UMinho PhD/MSc Covers and Title Pages

## Overview

This repository provides a reusable LaTeX package for generating PhD thesis and MSc dissertation covers for the University of Minho (UMinho).

The package supports:

- Full unfolded covers, including the front cover, spine, and back cover.
- Inside covers.
- Title pages.
- MSc and PhD-specific color schemes.
- Official NewsGotT typography.
- Independently configurable spine titles and author names.
- Multiple supervisors.
- Optional specialization fields.

The project is a work in progress.

## Implementation

The original PSTricks implementation has been replaced entirely with TikZ. All typography, university logos, colors, page layouts, and rendering commands are encapsulated in a single LaTeX package, `uminhocover.sty`.

The package is independent of the document class and is designed to preserve the host document's fonts, margins, and geometry settings.

XeLaTeX is required because the package uses `fontspec` to load the official UMinho NewsGotT fonts.

## Usage

Load the package with the appropriate academic degree option:

```latex
\usepackage[master]{uminhocover}
```

For a PhD thesis:

```latex
\usepackage[doctorate]{uminhocover}
```

The package defaults to `master` if no option is specified.

### Metadata

```latex
\CoverAuthor{Full Author Name}
\SpineAuthor{Short Author Name}

\CoverTitle{Dissertation Title}
\SpineTitle{Short Dissertation Title}

\CoverUniversity{Universidade do Minho}
\CoverSchool{Escola de Engenharia}

\CoverCourse{Master's Program}
\CoverSpecialization{Area of Specialization}

\CoverSupervisorLabel{%
    Trabalho realizado sob a orientação do Professor%
}

\CoverSupervisor{Doutor Nome Completo}

\CoverMonth{dezembro}
\CoverYear{2026}
```

Multiple supervisors can be specified by calling `\CoverSupervisor` repeatedly.

### Generating Pages

Each page can be generated independently using the following commands:

```latex
\MakeFullCover
\MakeInsideCover
\MakeTitlePage
```

### Compilation

Compile the document using XeLaTeX:

```bash
xelatex cover.tex
xelatex cover.tex
```

Two compilation passes are recommended to ensure correct absolute positioning of TikZ elements.

## Page Dimensions

| Page | Width | Height |
|---|---:|---:|
| Full unfolded cover | 440 mm | 297 mm |
| Inside cover | 440 mm | 297 mm |
| Title page | 210 mm | 297 mm |

## Color Schemes

| Element | MSc | PhD |
|---|---|---|
| Outside cover | White | Cool Gray 7 |
| Outside cover lettering | Gray | White |
| Inside cover | Cool Gray 7 | Red |
| Title page | White | White |
| Title page lettering | Gray | Gray |

## Design and Printing Considerations

The cover layout is based on the official Adobe Illustrator templates provided by the University of Minho.

The original Illustrator template includes a 3 mm bleed allowance to accommodate trimming during the printing process. Additionally, the spine includes a 3.5 mm allowance on each side, totaling 7 mm, to accommodate adjustments based on paper thickness and the number of pages.

The original template measurements were obtained using PDF-XChange Editor.

The current implementation uses fixed page and spine dimensions. These dimensions may need to be adjusted according to the printing company's specifications.

## Project Status

The project remains under active development. Currently, only the School of Engineering logo is supported.

Planned improvements include:

- Support for the School of Sciences logo.
- Support for the School of Medicine logo.
- Include in a thesis/dissertation template. **Note:** Given that some of the best practices of typography are not regarded in the [Executive Order RT-31/2019](https://alunos.uminho.pt/PT/estudantes/Paginas/InfoUteisFormatacao.aspx) - the document that is this project's basis -, a more generalized and light template would suffice. For instance, André Miède's Classic Thesis has many features regarding typographic best practices; however, if it is used with some packages might clash and errors can occur, if bigger changes are introduced. Also, all that functionality isn't necessary (sadly because that template is really good). At the minimum, _**the objective is to provide a LaTeX class**_ that can be used with whatever template you would want. **Given that this project's audience is all UMINHO academic community, other cases in UMINHO's Graphical Identity Manual could be added, like envelope formatting - this is more related to faculty members than to students.**

## Disclaimer

This is an unofficial LaTeX implementation of the University of Minho cover templates. Users should verify the generated documents against the university's current graphical standards and submission requirements before printing or submitting their academic work.

![imagem](https://user-images.githubusercontent.com/944511/144550137-d5769a35-1cb7-4099-a44e-0273a6009470.png)

The following image is the front cover for a UM School of Engineering thesis or dissertation. 

![imagem](https://user-images.githubusercontent.com/944511/144553355-568b7e34-7cb4-4ba2-bbad-aae150cccdce.png)







