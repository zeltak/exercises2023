# exercises2023

Exercise sheets for an R / data-science course ("Advanced data science for Geographers"),
written as Quarto (`.qmd`) documents. Each lesson has lecture exercises and homework, most with a
matching answers file, plus the CSV datasets the exercises use.

## Layout

| Path | Contents |
| --- | --- |
| `L2/` ... `L5/` | Lessons 2-5: lecture exercises, homework, and answer files, with their datasets. Some folders also hold rendered HTML support files (`*_files/`). |
| `L8_Full/` ... `L11_Full/` | Lessons 8-11 in the same format (lecture, lecture answers, homework, homework answers, data). |
| `ADS/` | Alternative/updated exercise sets per lesson (L2-L4, L7-L11), e.g. file management and Git (L3), RStudio projects and R Markdown (L4), ggplot2 (L7), dplyr/pipes (L8), tidying data (L9). `ADS/l4/l4_notes.qmd` is a slide deck. |
| `All_here/` | One combined exercise file per lesson (`L2.qmd` ... `L11.qmd`) with all datasets in one folder. |
| `Data/` | Shared datasets (`beersheva.csv`, `Forbes2000.csv`, `whaledata.csv`). |
| `exercises2023.Rproj` | RStudio project file. |

Topics progress from R basics (objects, vectors, data frames) through importing data, base and
ggplot2 plotting, dplyr/tidyr data manipulation, dates with lubridate, and basic statistics.

## Usage

1. Install R, RStudio (or Quarto on its own), and the packages the exercises load, mainly:
   `tidyverse` (`ggplot2`, `dplyr`, `readr`), `lubridate`, `data.table`, `scales`, `car`,
   `vioplot`, `corrgram`, and data packages such as `nycflights13`, `gapminder`, `babynames`,
   `Lahman`, `nasaweather`, `fueleconomy`.
2. Open `exercises2023.Rproj` in RStudio so relative paths to the CSV files resolve.
3. Open a lesson's `.qmd` file and run the chunks, or render it with `quarto render <file>.qmd`.

The `*_Ans` / `*_answers` files contain the worked solutions.
