# Olympic Medal Analysis

**Author:** Brady Shaw  
**Course:** Statistical Computing  
**Tools:** R, knitr, LaTeX (.Rnw)

## Overview

This project demonstrates practical data science workflows in R using Olympic data. 
It covers web scraping, optical character recognition (OCR), regular expressions, 
data cleaning, table formatting, and tidy data transformation — all compiled into a 
reproducible report using knitr and LaTeX.

## Topics Covered

- **Web Scraping** — scraping the all-time Olympic medal table from Wikipedia using `rvest`
- **Regular Expressions** — extracting and cleaning country names and abbreviations with `stringr`
- **OCR** — extracting Summer Olympics host city data from images using `tesseract` and `magick`
- **Tidy Data** — transforming wide data to long format with a tidyverse pipeline
- **Table Formatting** — producing publication-ready LaTeX tables with `kableExtra`
- **Visualization** — boxplots for medal distributions and standardized variable comparisons

## Repository Structure
```
olympic-medal-analysis/
├── olympic-medal-analysis.Rnw   # Main source file (R + LaTeX)
├── data/
│   ├── Olympics_1.jpg           # OCR source image (host cities part 1)
│   └── Olympics_2.jpg           # OCR source image (host cities part 2)
└── README.md
```

## Requirements

Install the following R packages before compiling:
```r
install.packages(c(
  "httr", "XML", "rvest", "tidyverse", "stringr",
  "knitr", "kableExtra", "tesseract", "magick", "dplyr", "MASS"
))
```

## How to Compile

1. Open `olympic-medal-analysis.Rnw` in RStudio
2. Click **Compile PDF** (or use `knitr::knit()` in the console)
3. The report will be generated as a PDF

## Key Results

- Built a cleaned medal table ranking countries by all-time Olympic medals (1896–2024)
- Extracted and structured Summer Olympics host city data from raw OCR output
- Demonstrated how a tidyverse pipeline can replace verbose base R reshape code
