- Several functions, most of which are for download functions, are not expected to pass lint checks as there are many `if ... else ...` statements or `methods::is` calls, etc. To bypass this, one can manually wrap a function with `# nolint start` and `# nolint end` ([Reference](https://lintr.r-lib.org/reference/exclude.html)), for example:

#### Before
```r
download_something <- function () {
    if (...) {download.file(...)} else { return(NULL) }
}
```


#### After
```r
# nolint start
download_something <- function () {
    if (...) {download.file(...)} else { return(NULL) }
}
# nolint end
```

It should be noted that bypassing should be allowed to functions with cyclomatic complexity only. Codes in general should abide by the general style guidance from linters. To see whether there is cyclomatic complexity, please run linter this code in RStudio Addins > Lint current file

<img width="292" alt="image" src="https://github.com/Spatiotemporal-Exposures-and-Toxicology/NRTAPmodel/assets/25448786/d2a8e87b-e35b-43bb-b19e-fdb6b6f88689">

After linting, a tab named "Markers" will appear at the third quadrant (given that your RStudio is in default panel configurations). 