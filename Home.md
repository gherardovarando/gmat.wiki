### Useful links for development
- ChangeLog [GNU guidelines](https://www.gnu.org/prep/standards/html_node/Change-Logs.html).
- CRAN guide, [Writing R extensions](https://cran.r-project.org/doc/manuals/R-exts.html).
- Github CRAN [mirror](https://github.com/cran/gmat) of latest stable version of `gmat`.
- Official CRAN [page](https://cran.r-project.org/web/packages/gmat/index.html) of `gmat`.
- Some reference, big packages: [ggplot2](https://github.com/tidyverse/ggplot2), [bnlearn](https://CRAN.R-project.org/package=bnlearn) and [igraph](https://github.com/igraph/rigraph).

### Useful commands for development
- Generate pdf manual (from bash console)
```bash
R CMD Rd2pdf gmat/
```
- Check for CRAN (from bash console)
```bash
R CMD build .
R CMD check gmat_*.tar.gz --as-cran --no-manual
```
- Genereating `README.md` (from R console)
```R
rmarkdown::render("README.Rmd")
```
Inside `README.Rmd` it is already specified it will be `md_document` with variant `markdown_github`.