### Useful links for development
- CRAN guide, [Writing R extensions](https://cran.r-project.org/doc/manuals/R-exts.html).

### Useful commands for development
- Generate pdf manual (from bash console)
```bash
R CMD Rd2pdf gmat/
```
- Check for CRAN (from bash console)
```bash
R CMD build .
R CMD check gmat_*.tar.gz --as-cran
```
- Genereating `README.md` (from R console)
```R
rmarkdown::render("README.Rmd")
```
Inside `README.Rmd` it is already specified it will be `md_document` with variant `markdown_github`.