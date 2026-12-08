# MJCIS LaTeX template

**English** · [العربية](README.ar.md)

[![Compile template](https://github.com/helghareeb/mjcis-latex-template/actions/workflows/build.yml/badge.svg)](https://github.com/helghareeb/mjcis-latex-template/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/helghareeb/mjcis-latex-template?label=template)](https://github.com/helghareeb/mjcis-latex-template/releases/latest)
[![Licence: LPPL 1.3c](https://img.shields.io/badge/licence-LPPL%201.3c-blue)](LICENSE)

The official template for manuscripts submitted to the **Mansoura Journal for Computer and
Information Sciences (MJCIS)**, https://mjcis.journals.ekb.eg. Version 2.1 is for the 2027
volume (volume 22).

> [!IMPORTANT]
> MJCIS accepts manuscripts prepared with this LaTeX template only. Word (.docx) files are not
> accepted.

<p align="center">
  <a href="https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf"><img src="docs/preview-1.png" width="48%" alt="First page of the sample article"></a>
  <a href="https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf"><img src="docs/preview-2.png" width="48%" alt="Second page of the sample article"></a>
</p>

## Contents

- [Quick start](#quick-start)
- [Files](#files)
- [Writing on Overleaf](#writing-on-overleaf)
- [Compiling on your own computer](#compiling-on-your-own-computer)
- [Troubleshooting](#troubleshooting)
- [Submitting](#submitting)
- [Questions and problems](#questions-and-problems)
- [Licence](#licence)

## Quick start

| I want to… | Do this |
|---|---|
| Write on **Overleaf** (recommended) | [**Open the template in Overleaf**](https://www.overleaf.com/docs?snip_uri=https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip). It creates your own copy of the template in your Overleaf account. A free account is enough. |
| Write on **my computer** | [**Download the template (zip)**](https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip), unzip it, and compile `main.tex` with pdfLaTeX + Biber. |
| See what the article looks like | [**Sample PDF**](https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf) |
| Keep my paper on **GitHub** | Click **Use this template** at the top of this page. |

All versions are listed under [Releases](https://github.com/helghareeb/mjcis-latex-template/releases).

## Files

| File | What it is |
|---|---|
| `main.tex` | Your article. It is also the guide for authors: read it, then replace its text with yours. |
| `references.bib` | Your references (BibLaTeX/BibTeX format). |
| `figures/` | Your figure files (PDF, PNG or JPG). |
| `mjcis.cls` | The journal class. **Do not edit it.** |
| `mjcis-logo.png` | The journal logo, used by the class. Keep it next to `main.tex`. |
| `README.md`, `README.ar.md` | These instructions, in English and Arabic. |

## Writing on Overleaf

1. Click [**Open the template in Overleaf**](https://www.overleaf.com/docs?snip_uri=https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip)
   and log in. Overleaf creates a new project in your account.
   Or download the zip and, in Overleaf, choose **New Project → Upload Project** and select the
   zip. Do not unzip it first.
2. Keep the compiler at **pdfLaTeX** (**Menu → Compiler**) and the main document at `main.tex`.
3. Write in `main.tex`, add your references to `references.bib`, upload your figures to
   `figures/`, and click **Recompile**. Overleaf runs Biber for the references automatically.
4. To share the paper with your co-authors, use **Share** in your project.

The template compiles in a few seconds, well within the time limit of the free Overleaf plan.

## Compiling on your own computer

You need a recent TeX distribution: **TeX Live 2023 or later**, **MiKTeX** (kept up to date) or
**MacTeX 2023 or later**. Compile with **pdfLaTeX** and **Biber**:

```
latexmk -pdf main
```

or, step by step:

```
pdflatex main
biber main
pdflatex main
pdflatex main
```

### Editor settings

- **TeXstudio**: the first lines of `main.tex` tell TeXstudio to use pdfLaTeX and Biber. If the
  references still show as **[?]** or as bold keys, set *Options → Configure TeXstudio → Build →
  Default Bibliography Tool* to **Biber**.
- **TeXworks / TeXShop**: choose *pdfLaTeX*; run *Biber* (not BibTeX) once, then pdfLaTeX twice.
- **VS Code (LaTeX Workshop)**: use the default `latexmk` recipe.

### Packages the template uses

All of them are part of a full TeX Live / MacTeX installation and of Overleaf. MiKTeX installs
missing packages on first use when *Install missing packages on-the-fly* is set to *Yes* or
*Ask*.

<details>
<summary>List of packages</summary>

`stix2-type1`, `sourcesans` (older distributions: `sourcesanspro`), `inconsolata`, `biblatex`,
`biblatex-ieee`, `biber`, `csquotes`, `kvoptions`, `etoolbox`, `iftex`, `xcolor`, `graphics`,
`tools`, `booktabs`, `multirow`, `float`, `enumitem`, `threeparttable`, `lastpage`, `fancyhdr`,
`titlesec`, `lineno`, `geometry`, `caption`, `hyperref`, `microtype`, `siunitx`,
`algorithms`, `algorithmicx`, and as substitutes `newtx`, `lm`.

</details>

Install a missing package with:

- **TeX Live / MacTeX**: `tlmgr install <package>` for the package named in the error or warning
  (for example `tlmgr install stix2-type1 biblatex-ieee`), or update everything with
  `tlmgr update --self --all`.
- **Ubuntu / Debian**: `sudo apt install texlive-latex-extra texlive-fonts-extra texlive-bibtex-extra texlive-science biber`
- **MiKTeX**: open *MiKTeX Console → Updates → Check for updates*, then compile. Missing
  packages are installed on first use.

If a font or the IEEE reference style is missing, the template still compiles with a close
substitute and prints a warning that names the package to install. The Editorial Office
typesets the final article with the journal fonts, so a substitute font does not affect your
submission.

## Troubleshooting

| Problem | Fix |
|---|---|
| References show as **[?]** or as bold citation keys | Run **Biber**, not BibTeX, then pdfLaTeX twice (see *Editor settings*). |
| `I found no \citation commands` | Your editor ran BibTeX. Switch the bibliography tool to Biber. |
| `Found biblatex control file version x, expected version y` | Your `biblatex` and `biber` versions do not match. Update the whole distribution (TeX Live: `tlmgr update --self --all`; MiKTeX: *Check for updates*). |
| `File 'stix2.sty' not found` or another missing `.sty` | Install the package (see above) or update your distribution. |
| Class warning *designed for pdfLaTeX* | Switch the compiler to pdfLaTeX. XeLaTeX and LuaLaTeX are not supported. |
| Overleaf: *compile timed out* | The template itself compiles in a few seconds. Large images slow it down: use PDF figures, or JPG/PNG at about 300 dpi, not more. Do not draw large plots with TikZ/PGFPlots on every compile; save them as PDF in `figures/`. |

## Submitting

1. In `main.tex`, keep `layout=preprint`. It adds line numbers for the reviewers and leaves out
   dates and the DOI. Leave the *Editorial Office use only* fields empty.
2. Give the ORCID iD of every author (`\author[0000-0000-0000-0000]{Name}`).
3. Compile, check the PDF, and submit through https://mjcis.journals.ekb.eg :
   - the **PDF** of your manuscript, and
   - a **ZIP of the source files**: `main.tex`, `references.bib`, the `figures/` folder and any
     other file your article needs. On Overleaf: **Menu → Download → Source**.
4. After acceptance, the Editorial Office switches the layout to `publish` and adds the volume,
   pages, dates and DOI.

## Questions and problems

[Open an issue](https://github.com/helghareeb/mjcis-latex-template/issues/new/choose) (Arabic or
English), or write to the Editorial Office through the journal website. Changes between versions
are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

The class file and the template are distributed under the LaTeX Project Public License 1.3c
(see [LICENSE](LICENSE)). You may use the sample text in `main.tex` freely as the starting point
of your manuscript.
