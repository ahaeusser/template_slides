# LaTeX Beamer slide template

A 16:9 presentation template with automatic section outlines, layouts for two to five columns, and examples for tables, equations, code, and citations. The Boadilla theme pairs steel-blue headings with Latin Modern text.

**[View the full PDF](template_slides.pdf)** · [Quick start](#quick-start) · [Slide examples](#slide-examples) · [Customize the template](#customize-the-template)

Select a slide to enlarge it or its caption to open the LaTeX source.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="docs/previews/cover.png"><img src="docs/previews/cover.png" alt="Title page with a single author, affiliation and profile links"></a><br>
      <a href="config/metadata.tex">Title page</a>
    </td>
    <td width="50%" align="center">
      <a href="docs/previews/outline.png"><img src="docs/previews/outline.png" alt="Numbered agenda with six sections"></a><br>
      <a href="template_slides.tex">Section outline</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/previews/table.png"><img src="docs/previews/table.png" alt="A data table alongside a bulleted list"></a><br>
      <a href="slides/02_columns.tex">Table and text</a>
    </td>
    <td width="50%" align="center">
      <a href="docs/previews/blocks.png"><img src="docs/previews/blocks.png" alt="Three equal-height blocks with different amounts of text"></a><br>
      <a href="slides/04_blocks.tex">Equal-height blocks</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/previews/icons.png"><img src="docs/previews/icons.png" alt="Font Awesome icons with their LaTeX commands"></a><br>
      <a href="slides/03_elements.tex">Presentation icons</a>
    </td>
    <td width="50%" align="center">
      <a href="docs/previews/code.png"><img src="docs/previews/code.png" alt="An explanation alongside an R regression example"></a><br>
      <a href="slides/03_elements.tex">Text and code</a>
    </td>
  </tr>
</table>

## Quick start

1. Set the title, author, affiliation, profile links, and date in [config/metadata.tex](config/metadata.tex).
2. Choose the [slide examples](#slide-examples) you want to keep. Replace the sample text, add images to [figures/](figures/), and update [references.bib](references.bib).
3. Arrange the sections in [template_slides.tex](template_slides.tex). Update the `\input` lines if you rename or remove files.
4. Compile the main file from the project root with `latexmk`.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error template_slides.tex
```

The result is [template_slides.pdf](template_slides.pdf). The examples compile with built-in figure placeholders, so you can try the template before adding any images.

<details>
<summary>Build with pdfLaTeX and BibTeX without latexmk</summary>

```sh
pdflatex template_slides.tex
bibtex template_slides
pdflatex template_slides.tex
pdflatex template_slides.tex
```

Repeat the full sequence after changing sections or references to refresh the outlines, citations, and frame count.

</details>

## Slide examples

| Source | Examples |
| --- | --- |
| [01_basics.tex](slides/01_basics.tex) | Single-column slides, square bullets, and numbered lists |
| [02_columns.tex](slides/02_columns.tex) | Nine layouts with two to five columns for text, figures, and tables |
| [03_elements.tex](slides/03_elements.tex) | Figures, tables, equations, citations, icon galleries, and code |
| [04_blocks.tex](slides/04_blocks.tex) | Standard, example, and alert blocks, including equal-height rows |
| [05_closing.tex](slides/05_closing.tex) | Summary, thank-you slide, and bibliography |
| [06_appendix.tex](slides/06_appendix.tex) | Supplementary slides |

## Customize the template

### Authors and profile links

The title page shows **one author by default**. In [config/metadata.tex](config/metadata.tex), remove the leading `%` from the following line to show two authors side by side. Add it back to return to one author.

```latex
% \secondauthortrue
```

Edit the `authorone...` and `authortwo...` fields independently. Replace the default GitHub, LinkedIn, and ORCID URLs in `\href` with each author's profile links. Recompiling updates the title page, thank-you slide, and PDF author metadata.

### Equal-height blocks

For two columns, give `\twoequalblockcolumns` one `{heading}{body}` pair per column.

```latex
\begin{frame}[t]{Study design}
    \twoequalblockcolumns
        {Data}{Monthly sales from 24 stores.}
        {Method}{Fit a separate model for each store and compare forecasts
                  against the final three months of sales.}
\end{frame}
```

The tallest body sets the row height. Shorter blocks keep their text at the top. Keep headings on one line. For three columns, use `\equalblockcolumns` and add a third pair for the alert block.

### Column widths and figures

The examples use `columns[T,onlytextwidth]` to align the tops of columns and leave space between them. Widths below are fractions of `\textwidth`.

| Columns | Layout | Widths |
| ---: | --- | --- |
| 2 | Equal text columns | 0.48 each |
| 2 | Text and a wide figure | 0.28 / 0.68 |
| 2 | Wide table and text | 0.62 / 0.34 |
| 3 | Text or figures above text | 0.31 each |
| 4 | Text or figures with short labels | 0.23 each |
| 5 | Short bullets or figures with labels | 0.18 each |

Use `\figureplaceholder[4cm]{Figure placeholder}` to reserve space. The optional argument sets the height. To add an image, replace the placeholder with the following command. The image fits the current column and keeps its aspect ratio.

```latex
\includegraphics[width=\linewidth,height=4cm,keepaspectratio]
    {figures/your-figure.pdf}
```

### Code and icons

**Code.** The `rcode` style in [config/listings.tex](config/listings.tex) uses Source Code Pro at `\footnotesize` on a light-gray background. It preserves indentation and wraps long lines. The template loads `listings` and `sourcecodepro` in the preamble.

- Use `\begin{frame}[t,fragile]{Text and code}` for frames containing `lstlisting`. Keep `\end{frame}` on its own line.
- Set `language=Python` to change languages, or use `\lstinputlisting[style=rcode]{script.R}` for an external R file.
- Use `\lstinline|code|` for inline code.

**Icons.** The two [Font Awesome 5 galleries](slides/03_elements.tex) pair each icon with its LaTeX command. Use `\iconexample{\faThumbsUp}{Pros}` for a gallery row, `\faThumbsUp` inline, or `\item[\faThumbsUp]` for a custom bullet. The template loads `fontawesome5`, including `\faOrcid`.

### Theme and navigation

Edit [config/preamble.tex](config/preamble.tex) to change the theme without editing slide content.

| Setting | Default |
| --- | --- |
| Primary color | `steelblue` (`#4682B4`) for headings, links, and standard blocks. Example and alert blocks use green and red. |
| Title page | Left-aligned `\huge` title and `\Large` subtitle. The date appears only here. |
| Slide headings | The section name appears above the frame title. Use `\framesubtitle{Custom label}` to override it on one slide. |
| Agenda | `\outlineframe` shows the full outline. Each section starts with `\outlineframe[currentsection]` to highlight the current section. |
| Footer | Current and total frame numbers at bottom right, including the appendix. The thank-you slide shows only the message, author names, and “Questions?” |

<details>
<summary>Refresh the README previews</summary>

After rebuilding the PDF, run this PowerShell snippet from the project root with Poppler's `pdftoppm` on your path. Adjust the page numbers if you reorder the slides.

```powershell
$pages = @{ cover = 1; outline = 2; table = 9; icons = 21; code = 23; blocks = 28 }
foreach ($name in $pages.Keys) {
    $page = $pages[$name]
    pdftoppm -scale-to 960 -png -singlefile -f $page -l $page template_slides.pdf "docs/previews/$name"
}
```

</details>
