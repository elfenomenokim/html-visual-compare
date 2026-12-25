<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/logo.svg" width="96" height="96" alt="html-visual-compare logo: reference, candidate and a marked difference">

# html-visual-compare

**Does your page match the design? Get a score for each screen width, with every change boxed.**

[한국어](https://github.com/elfenomenokim/html-visual-compare/blob/main/README.ko.md) · [Install](#install) · [First use](#first-use) · [Reference](https://github.com/elfenomenokim/html-visual-compare/blob/main/docs/reference.md)

[![PyPI](https://img.shields.io/pypi/v/html-visual-compare)](https://pypi.org/project/html-visual-compare/) [![tests](https://github.com/elfenomenokim/html-visual-compare/actions/workflows/tests.yml/badge.svg)](https://github.com/elfenomenokim/html-visual-compare/actions/workflows/tests.yml) [![license](https://img.shields.io/github/license/elfenomenokim/html-visual-compare)](https://github.com/elfenomenokim/html-visual-compare/blob/main/LICENSE)

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/hero.png" width="820" alt="The reference page, your page, and the differences boxed in yellow, with likeness 98.74 at 1440 px">
</p>

You changed a stylesheet, or rebuilt a page from a mock-up, and now you squint at two tabs. html-visual-compare photographs both pages in a browser, scores how alike they are from 0 to 100 and marks what moved.

Use it to ask:

- Did we build what the design shows?
- Did that code change move anything on the page?
- Does the rebuilt page match the original site?

## Why use it

- **Layout and looks get separate scores.** You can tell a moved card from a changed font. The headline score, `likeness`, is their average.
- **It names what changed.** Each boxed region comes with the CSS selector of your page's element.
- **No baseline or test project first.** Point it at two URLs or files. A design exported as PNG works as the reference too (step 4).
- **One report to look through.** `report.html` puts reference, yours and the difference side by side, at 1440, 768 and 390 px. It loads the images next to it, so share the whole folder.

Keeping regression tests in CI already? [Playwright's screenshot assertions or BackstopJS](https://github.com/elfenomenokim/html-visual-compare/blob/main/docs/reference.md#how-it-compares) fit better.

## Install

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) first; it brings Python (3.9 or later) if you have none.

```sh
uv tool install html-visual-compare --with-executables-from playwright
playwright install chromium
```

You can skip the second line if Google Chrome or Chromium is installed. Command not found? Run `uv tool update-shell` and open a new terminal.

## First use

**1. Install it** as above.

**2. Get the two sample pages.** In Windows PowerShell, type `curl.exe`.

```sh
curl -sSO https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/demo/a.html
curl -sSO https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/demo/b.html
```

**3. Compare them.**

```sh
html-visual-compare --reference a.html --candidate-html b.html --output-dir out
```

The likeness is 98.74 at 1440 px, 97.75 at 768 and 95.99 at 390, as in the picture (fonts on your machine may shift it slightly). Each is the average of `layout_similarity` and `image_similarity`, printed beside it. Open `out/report.html`.

Small changes in text or colour lower the score only a little, so look at the boxes.

**4. Compare your own pages.** Here the reference is a live page and yours is a file. If yours is a URL, write `--candidate` instead of `--candidate-html`.

```sh
html-visual-compare --reference https://example.com --candidate-html ./page.html --output-dir out
```

If the reference is a PNG design, save it as `1440.png` in a folder `shots` and use `--reference-images` in place of `--reference`.

```sh
html-visual-compare --reference-images shots --candidate-html ./page.html --output-dir out --widths 1440
```

Using a coding agent? Ask it: "Follow https://github.com/elfenomenokim/html-visual-compare/blob/main/AGENTS.md and compare my page with the design."

## Before you use it

- **It opens each address fresh and takes a picture.** It does not click, hover or sign in.
- **Compare on one computer.** Other fonts give other pixels for the same HTML.
- **A score is not a pass or fail.** The exit code does not depend on it; set your own threshold from the JSON.
- **Judge by the boxes, not only the number.** The same page captured twice can score 99.x.
- **Tried by hand on a Mac.** Linux and Windows run the sample pages in the automated tests.

[All options, the Python library, output files and limits](https://github.com/elfenomenokim/html-visual-compare/blob/main/docs/reference.md) · [Changes](https://github.com/elfenomenokim/html-visual-compare/blob/main/CHANGELOG.md) · [Contributing](https://github.com/elfenomenokim/html-visual-compare/blob/main/CONTRIBUTING.md)

---

If it caught a change your eyes missed, a star helps others find it. A wrong score? [Open an issue](https://github.com/elfenomenokim/html-visual-compare/issues).

[MIT](https://github.com/elfenomenokim/html-visual-compare/blob/main/LICENSE)
