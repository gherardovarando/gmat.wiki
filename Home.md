### Useful links for development
- CRAN guide, [Writing R extensions](https://cran.r-project.org/doc/manuals/R-exts.html).

### Useful commands for development
#### Generate pdf manual (from bash console)
```bash
R CMD Rd2pdf gmat/
```
#### Check for CRAN (from bash console)
```bash
R CMD build .
R CMD check gmat_*.tar.gz --as-cran
```
#### Genereating `README.md`
```R
rmarkdown::render("README.Rmd")
```
Inside `README.Rmd` it is already specified it will be `md_document` with variant `markdown_github`.

#### Styling code following tidyverse [style guide](https://style.tidyverse.org/)
```R
usethis::use_tidy_style() # rewrites files
devtools::lint() # static check
```

#### Execute from ssh R script not linked to the terminal
```bash
screen -d -m Rscript <script.R> &
```
In that way the process won't be killed even if the ssh connection times out.

#### Git squash merge (to keep commit history as clean as possible)
```bash
git checkout master
git merge --squash <branch>
git commit
```