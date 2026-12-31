# teaching-tools
Various scripts and utilities for assisting teaching including grading

These scripts came about from repetitive tasks I wanted to automate while grading.
There are other repositories for MySchool and CANVAS related tools
* MyCanvas:  abstraction layer and tools for CANVAS https://github.com/ru-engineering/mycanvas
* RU Canvas Tools:  RU internal tools for CANVAS (private) https://projects.cs.ru.is/projects/canvas-tools

## Getting started

Install Python 3 and Git. Download the scripts and run the examples from the
repository root. The first two examples use only the Python standard library.
On Windows you can use `py -3` in place of `python3`.

```sh
git clone https://github.com/foleyj2/teaching-tools.git
cd teaching-tools
```

### Calculate a grade

```sh
python3 listcalc.py --stoplen 3 --maxval 10
```

Enter `7`, `8` and `9` on separate lines. After the third score you should see
`24/30` and `80.0%`. The calculator then starts another group of three. Enter
`q` to quit. The script prints `Quit!` and exits with status 1. Calculations
are saved in a timestamped `listcalc-*.log` file in the current directory.

### Try anonymous filenames on the sample files

```sh
python3 anon-files.py Tests/AnonFiles
```

Look in `Tests/AnonFiles/Anon` for copies named `1.txt` through `4.txt`. The
originals stay in place. Each run shuffles the order and can overwrite previous
copies. Keep the printed filename mapping private. The script only changes
filenames, so check the contents and embedded metadata before sharing files.

### Read comments from the sample PDF (optional)

On Debian 13, install [python3-poppler-qt5](https://packages.debian.org/trixie/python3-poppler-qt5)
with the system package manager. Use the system Python so it can find the
`popplerqt5` module.

```sh
/usr/bin/python3 extract-pdf-annotations.py Tests/testpdfannotations.pdf
```

The script prints the page numbers and comments to the terminal. With the
Debian 13 package the sample produces 28 comments across two pages.

## Tool overview

* anon-files.py: copies files with randomized numeric filenames
* bind-pdfs.sh: combines files ending in `SEC1.pdf`, `SEC2.pdf` and `SEC3.pdf`
  from the current directory into one PDF per section under `bound-pdfs/`.
  Requires Bash and `pdfunite` (part of [poppler-utils](https://packages.debian.org/trixie/poppler-utils) on Debian).
* extract-pdf-annotations.py: prints PDF comments for grading (see the example above)
* listcalc.py: takes lists of numbers from standard input and outputs a calculated grade
* presentation-cutter.py: crops a scanned feedback sheet using `pdfcrop`
  (part of [texlive-extra-utils](https://packages.debian.org/trixie/texlive-extra-utils) on Debian).
  Run `python3 presentation-cutter.py form.pdf top.pdf top` with your own
  `form.pdf`. The last argument can be `top`, `mid` or `bot`. Use a fresh output
  filename and check that the file was created even if the script exits successfully.
  **Cropping does not redact the page.** The PDF can still contain other
  students' feedback outside the visible area. Do not share it as a redacted copy.
