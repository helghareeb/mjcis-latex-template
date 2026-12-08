# MJCIS LaTeX template (version 2.1, for 2027)

Template for manuscripts submitted to the **Mansoura Journal for Computer and Information
Sciences (MJCIS)**, https://mjcis.journals.ekb.eg

**MJCIS accepts manuscripts prepared with this LaTeX template only. Word (.docx) files are not
accepted.**

## Get the template

- **Download:** [MJCIS-LaTeX-template.zip](https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip) (latest version) ·
  [sample PDF](https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf) · [all versions](https://github.com/helghareeb/mjcis-latex-template/releases)
- **Open in Overleaf:** [open the template as a new Overleaf project](https://www.overleaf.com/docs?snip_uri=https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip)
  (free Overleaf account needed).
- **GitHub users:** click **Use this template** at the top of this page.

## Files

| File | What it is |
|---|---|
| `main.tex` | Your article. It is also the guide for authors: read it, then replace its text with yours. |
| `references.bib` | Your references (BibLaTeX/BibTeX format). |
| `figures/` | Your figure files (PDF, PNG or JPG). |
| `mjcis.cls` | The journal class. **Do not edit it.** |
| `mjcis-logo.png` | The journal logo, used by the class. Keep it next to `main.tex`. |

## Writing on Overleaf

1. Use the **Open in Overleaf** link above, or download the zip and in Overleaf choose
   **New Project → Upload Project** and select the zip (do not unzip it first).
2. Keep the compiler at **pdfLaTeX** (Menu → Compiler) and the main document at `main.tex`.
3. Write in `main.tex`, add references to `references.bib`, upload figures to `figures/`, and click
   **Recompile**. Overleaf runs Biber for the references automatically.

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
  references still show as **[?]** or bold keys, set *Options → Configure TeXstudio → Build →
  Default Bibliography Tool* to **Biber**.
- **TeXworks / TeXShop**: choose *pdfLaTeX*; run *Biber* (not BibTeX) once, then pdfLaTeX twice.
- **VS Code (LaTeX Workshop)**: use the default `latexmk` recipe.

### Packages the template uses

All are part of a full TeX Live / MacTeX installation and of Overleaf. MiKTeX installs missing
packages on first use when *Install missing packages on-the-fly* is set to *Yes* or *Ask*.

`stix2-type1`, `sourcesans` (older distributions: `sourcesanspro`), `inconsolata`, `biblatex`,
`biblatex-ieee`, `biber`, `csquotes`, `kvoptions`, `etoolbox`, `iftex`, `xcolor`, `graphics`,
`tools`, `booktabs`, `multirow`, `float`, `enumitem`, `threeparttable`, `lastpage`, `fancyhdr`,
`titlesec`, `lineno`, `geometry`, `caption`, `hyperref`, `microtype`, `siunitx`,
`algorithms`, `algorithmicx`, and as substitutes `newtx`, `lm`.

Install them with:

- **TeX Live / MacTeX**: `tlmgr install <package>` for the package named in the error or warning
  (for example `tlmgr install stix2-type1 biblatex-ieee`), or update everything with
  `tlmgr update --self --all`.
- **Ubuntu / Debian**: `sudo apt install texlive-latex-extra texlive-fonts-extra texlive-bibtex-extra texlive-science biber`
- **MiKTeX**: open *MiKTeX Console → Updates → Check for updates*, then compile; missing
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
| Overleaf: *compile timed out* | The template is kept light to compile within the free-plan time limit. Large images slow it down: use PDF figures or JPG/PNG of about 300 dpi, not larger. Avoid drawing large plots with PGFPlots on every compile; save them as PDF in `figures/`. |

## Submitting

1. In `main.tex`, keep `layout=preprint`: it adds line numbers for the reviewers and leaves out
   dates and the DOI. Leave the *Editorial Office use only* fields empty.
2. Compile, check the PDF, and submit through https://mjcis.journals.ekb.eg :
   - the **PDF** of your manuscript, and
   - a **ZIP of the source files**: `main.tex`, `references.bib`, the `figures/` folder and any
     other file your article needs. On Overleaf: **Menu → Download → Source**.
3. After acceptance, the Editorial Office switches the layout to `publish` and adds the volume,
   pages, dates and DOI.

## Questions and problems

Open an issue at https://github.com/helghareeb/mjcis-latex-template/issues , or write to the
Editorial Office through the journal website.

## Licence

The class file and the template are distributed under the LaTeX Project Public License 1.3c
(see `LICENSE`). You may use the sample text in `main.tex` freely as the starting point of
your manuscript.
