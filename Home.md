# R: alpha and beta

## Compiling the document
1. Edit `Rab.Rnw` or `my_api_keys.R` to specify your own API keys for FRED and Quandl. Sign up for free online at the referenced data sources [FRED](https://fred.stlouisfed.org/) and [Quandl](https://www.quandl.com/), and request API keys if you need them.
1. Run the command `R CMD Sweave Rab.Rnw` from the shell (or `Sweave('Rab.Rnw')` from within the R environment.) This will process the `.Rnw` file and execute the R code in it to produce `Rab.tex`.
1. Process the resulting `.tex` file as you normally would. Sometimes a couple of runs are necessary to pick up any new bibliography entries or table of contents entries.

To summarize:
```
$ R CMD Sweave Rab.Rnw
$ pdflatex Rab.tex
$ bibtex Rab.aux
$ pdflatex Rab.tex
$ pdflatex Rab.tex
```
You may be able to configure your favorite LaTeX IDE to do this automatically.