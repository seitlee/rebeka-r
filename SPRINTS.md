# STAT30340 / STAT40730 final project sprint handoff

**Start here.** The active draft uses Irish diet and exercise data. Resume from its handoff below. The original investment-funds sprint record follows it.

**Deadline.** Wednesday 16 December 2026 at 11:59 pm. Submit the commented `.qmd`, its rendered PDF showing all code and answers, and any required data files to **Final Project** on Brightspace. Only the last submission is marked. The project is individual work and accounts for 50% of the module grade. [Assignment brief, pp. 1–2](<STAT30340_STAT40730_Final-Project_26_27 (1).pdf>)

| Assessed work | Marks | Sprint |
| --- | ---: | --- |
| Quarto presentation and reproducibility | 5 | 1–5 |
| Part 1 · Analysis | 20 | 1–2 |
| Part 2 · R package | 13 | 3 |
| Part 3 · Functions/programming | 12 | 4 |
| **Total** | **50** | |

## Irish diet and exercise draft · 29 November 2026

- [x] **Sprint 1 · Dataset and report setup.** The student selected the CSO Survey on Income and Living Conditions table `SILCH22`. Saved the original export beside the new [Quarto source](submission-draft-v2/final-project.qmd) as [irish-diet-exercise-silch22.csv](submission-draft-v2/irish-diet-exercise-silch22.csv). Each row is a percentage for a habit, frequency band, survey year, age group, and sex category. Searched the R `datasets` index, indexed Kaggle listings, and the 2018–2026 TidyTuesday indexes for the table and related titles. The searches found no matching copy. [CSO release and data index](https://www.cso.ie/en/releasesandpublications/ep/p-hlsilc/healthandlifestylesurveyonincomeandlivingconditionssilc2025/data/) · [Official CSV](https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SILCH22/CSV/1.0/en)
- [x] **Sprint 2 · Part 1 analysis.** The CSV has 360 rows and no missing or duplicate keys. The detailed comparison uses four age groups and two sex categories. `group_rates` contains the 192 selected estimates across frequency bands. `daily_rates` contains 16 rows with daily exercise, fruit, and vegetable or salad percentages. Used base R and `purrr::map_dbl()` in Part 1. The 2025 rate table and exercise plot show the age and sex comparisons. Exercise increased from 2022 to 2025 in all eight groups, fruit consumption in five, and vegetables or salad in four.
- [x] **Sprint 3 · Part 2 demonstration.** Demonstrated `lattice::dotplot()` for 2025 sex gaps, `lattice::levelplot()` for changes since 2022, and `lattice::barchart()` for the full 2025 exercise frequency distribution. The report cites Deepayan Sarkar and interprets all three results.
- [ ] **Sprint 3 · Confirm package eligibility.** Reviewed all 16 PDFs in `lectures/`. The Functional Programming lecture teaches `purrr::map_dbl()` and the Data Visualisation lecture teaches base R plotting. `lattice` appears only in a discussion title used in a web-scraping example in Handling Different Data. Confirm whether the student used the package in any previous module before finalizing Part 2.
- [x] **Sprint 4 · S3 analysis.** `compare_daily_gaps()` reuses the Part 1 `daily` data and returns a `daily_gap_change` object. Its `print()` identifies the largest shift in either direction. Its `summary()` computes the median absolute gaps by habit and counts wider, narrower, unchanged, and reversed gaps. Its `plot()` compares the two years on a shared scale. The largest shift was 11.8 percentage points for daily vegetables or salad among people aged 18–34, from −2.8 to +9.0 points. Verified all 12 comparisons against the CSO CSV and checked ties, reordered inputs, incomplete or duplicate groups, and out-of-range percentages.
- [x] **Sprint 5 · Reproducibility and packaging.** Reproduced the [11-page PDF](submission-draft-v2/final-project.pdf) with `quarto render final-project.qmd --to pdf` using the local Qmd and CSV. Two runs matched in page images and extracted text. Checked all three sections, five figures, the printed results, and the embedded links to CSO and `lattice`. Independently matched the 24 daily-rate estimates and 24 heat-map labels to the source. Packaged the Qmd, its exact rendered PDF, and the original CSV in `submission-draft-v2/`.
- **Remaining submission check.** Part 2 lists `lattice` as provisional until the student confirms whether they used it in a previous module. Once confirmed eligible, remove the provisional sentence, render the Qmd again, and refresh the packaged PDF.

## Sprint 1 · Select the dataset and start the report

- [x] Ask the student which topics interest them and which packages were covered in this module. If that context is unavailable, shortlist datasets from a source suggested in the brief, such as Ireland’s Central Statistics Office or Open Data Portal, and flag any eligibility checks still open.
- [x] Choose data with categorical and numerical variables. Two categorical and three numerical variables are guidelines. Check the dataset title and publisher against built-in R datasets, Kaggle, and TidyTuesday, even when downloading from the original publisher. Record the source link and what was checked.
- [x] Inspect the rows and columns. Record what one row represents, the units of useful measures, and one comparison the data can support. If combining datasets, verify the join keys and check for dropped or duplicated observations.
- [x] Create `final-project.qmd` with PDF output, visible R code, and three named sections matching the assignment. Save the data beside the Qmd, import it by filename, cite the source, and render the first draft.

**Done when** the chosen dataset meets the eligibility rules, the student has a direction for the analysis, and the PDF renders with the data import and all three section headings. See brief pp. 2–3.

### Sprint 1 handoff · 28 November 2026

- The student chose finance or the stock market. The module package list was requested and is still pending. The draft uses base R to import the data. The brief requires `purrr` in Part 1.
- The selected data are the Central Bank of Ireland’s Irish Resident Investment Funds Statistics. The extract uses the `ie_data_invfunds` sheet in the workbook through 2026 Q1. [Open Data Portal record](https://data.gov.ie/dataset/irish-resident-investment-funds-statistics) · [Central Bank workbook](https://www.centralbank.ie/docs/default-source/statistics/data-and-analysis/other-financial-sector-statistics/investment-funds/investment-funds-data/ie-investment-funds-data.xlsx?sfvrsn=73db01d_78)
- Checked the built-in R `datasets` index for the title and related terms, searched Kaggle listings for the dataset title, filename, and publisher, and searched the official 2018–2026 TidyTuesday indexes for the title, publisher, and related terms. The searches found no matching copy. [R datasets index](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/00Index.html) · [TidyTuesday indexes](https://github.com/rfordatascience/tidytuesday#datasets)
- Created `irish-investment-fund-holdings.csv` and `final-project.qmd`. The CSV has 198 unique fund type × counterparty region × quarter rows from 2018 Q1 through 2026 Q1, with six columns and no missing values. Holdings are end-of-quarter euro millions for shares and other equity, debt securities, and deposits and loan claims.
- The extract reshapes asset stocks from one worksheet. For the other euro area, it sums the MFI and non-MFI source rows, which agree with all 162 available published subtotals within €1 million. For the rest of the world, it uses the published regional total. All 891 selected components map to the extract and there are no duplicate keys.
- Rendered `final-project.pdf` with Quarto, R, and Tectonic using `quarto render final-project.qmd --to pdf --pdf-engine tectonic`. Verified the visible R import, its 198-row and six-column output, and all three headings on the rendered page.
- Compare how equity and debt holdings changed across equity, bond, and mixed funds and the two counterparty regions. Sprint 2 starts with checking types and developing summaries for that question. Confirm the module package list before using any additional Part 1 packages.

## Sprint 2 · Analyse the data in Part 1

- [x] Introduce the data and the question or exploratory aim. Check variable types, missing values, and category labels. Explain cleaning decisions and their effect on the observations used.
- [x] Use only packages covered in this module. Include a meaningful call to at least one `purrr` function, for example to apply the same numerical summary across several measures.
- [x] Produce a table, numerical summaries, and graphical summaries that address the aim. Label units and groups. Explain each result in the report text, using the observed values or patterns to support the interpretation.
- [x] Close Part 1 with the conclusions supported by the analysis. Identify the prepared data object that Parts 2 and 3 will reuse.

**Done when** the rendered section takes the reader from the original data through preparation to a conclusion, and every table, figure, and numerical output has an interpretation. See brief pp. 2–3.

### Sprint 2 handoff · 28 November 2026

- Updated `final-project.qmd` and regenerated `final-project.pdf`. Part 1 checks the source fields, missing cells, category labels, and duplicate keys. It retains all 198 rows and prepares the `funds` data frame with factor labels and a `quarter_end` date for reuse in Parts 2 and 3.
- The endpoint table shows changes in billions of euro for each fund type and region. Base R plots show the equity and debt series, and the required `purrr::map_dbl()` calculates aggregate percentage changes in three holding measures. The module package list is still pending.
- Across the six groups, equity holdings rose 253.9%, debt holdings 87.7%, and deposits and loan claims 48.7%. The largest equity and debt increases were in the rest of the world. The plots show temporary declines in both leading series in 2022.
- Rendered from a clean folder containing the Qmd and CSV, then repeated the render with cached TeX resources. Checked all four pages, the six table rows, both figures, the visible R code and output, and the three part headings. Tectonic reports temporary paths for the figures generated during each render.
- Sprint 3 starts with a package that improves the holdings analysis. Confirm the chosen package was absent from this module and from the student's previous modules before developing the three demonstrations.

## Sprint 3 · Demonstrate three functions from a new R package

- [ ] Identify a package that improves a specific visualization, analysis, or model from Part 1. Confirm with the student that it was neither taught in this module nor used in any other module they attended. Select a package whose outputs display properly in a static PDF.
- [x] State the package’s purpose, why it is needed for this dataset, its authors, and its citation or reference. R’s `citation("packageName")` can supply the citation.
- [x] Demonstrate **three main functions** on the Part 1 data. For each, show the call and its output, then explain what the result adds to the analysis.

**Done when** a reader can identify all three functions, see their results in the PDF, and understand why this package was chosen. See brief pp. 3–4.

### Sprint 3 handoff · 28 November 2026

- Updated `final-project.qmd` and rendered `final-project.pdf` with a provisional Part 2 using Joshua Ulrich’s `TTR` package (0.24.4). The public UCD module descriptions list course topics, while package coverage requires lecture or lab materials. The student was unsure whether they had used `TTR`. Package eligibility remains open. [TTR citation](https://doi.org/10.32614/CRAN.package.TTR) · [STAT30340](https://hub.ucd.ie/usis/%21W_HU_MENU.P_PUBLISH?ACYR=2026&MODULE=STAT30340&TERMCODE=202600&p_tag=MODULE) · [STAT40730](https://hub.ucd.ie/usis/%21W_HU_MENU.P_PUBLISH?MODULE=STAT40730&p_tag=MODULE)
- Part 2 reuses `funds` and compares equity funds’ equity holdings with bond funds’ debt holdings in the rest of the world. `SMA()` smooths four quarters of holdings, `ROC()` measures quarter-to-quarter changes, and `runSD()` measures variation over four quarterly changes. The report shows two figures and a table of the biggest rises and falls.
- Verified the reported statistics against the CSV independently. Rendered from a clean folder and checked the Part 2 code, figures, numerical output, and DOI link in the PDF.
- Next open task is to check `TTR` against the current and previous modules. If eligible, remove the provisional note and regenerate the PDF. If it was used, select another eligible package and replace the demonstrations.

## Sprint 4 · Write a statistical function and its class methods

- [x] Choose a statistical model or a specific descriptive statistic that answers a question about the Part 1 data. Define the expected inputs and the information the result should contain.
- [x] Write and comment an R function or set of functions that performs the calculation and returns an object of an explicitly named **S3 or S4 class**. Explain the class and its contents in the report.
- [x] Implement `print()` for an S3 object or `show()` for an S4 object, plus `summary()` and `plot()`. Give the display and summary methods substantially different jobs. For example, display the main estimate briefly and have the summary compute and explain a more detailed breakdown. The methods must do substantive work beyond wrapping existing functions.
- [x] Run a working example on the Part 1 data. Show how the object is created, call each method on that object, and interpret the printed result, summary, and plot. Explain and cite any additional package used beyond the module.

**Done when** the example renders from a fresh session, each method dispatches on the stated class, and the PDF shows and explains all three results. See brief p. 4.

### Sprint 4 handoff · 28 November 2026

- Updated `final-project.qmd` and `final-project.pdf`. Part 3 defines the base R function `holdings_drawdown()` and its S3 class. It sorts dated holdings, calculates running peaks, and records the peak, trough, and recovery for each decline. It reuses `funds` from Part 1.
- The print method reports the deepest episode. The summary calculates recovery counts, median depth, and the observations below the peak for each episode. The plot highlights the deepest episode and its trough across the full series.
- Bond funds’ rest-of-world debt holdings fell 15.2% from December 2021 to December 2022, stayed below the prior peak for eight observed quarter ends, and recovered in March 2024. Verified the result independently and tested the methods with ties, unsorted dates, open episodes, and a series with no declines.
- Rendered the nine-page PDF from a fresh session in a folder with the Qmd and CSV. Verified the Part 3 code and all three method outputs. Sprint 5 is the final reproducibility and submission check. The Sprint 3 eligibility check for `TTR` remains open.

## Sprint 5 · Render and check the submission

- [x] Render frequently throughout the sprints. For the final check, put the Qmd and required data files together in a clean folder and run `quarto render final-project.qmd --to pdf`. Resolve any absolute paths, missing inputs, or dependencies on objects from an earlier R session.
- [x] Open the PDF and inspect all three sections. Check that code and answers are visible, plots and tables are legible, and nothing is clipped. Comment the code and add prose about every chunk and every output. Keep only important messages or warnings and explain each retained one.
- [x] Check all data and new-package citations. Use the native pipe `|>` wherever possible and explain any case that requires `%>%`.
- [x] Assemble the Qmd, its exact rendered PDF, and the CSV in the submission draft folder. The eligibility decision still governs the final Part 2 and PDF.

**Done when** the files to be submitted reproduce the PDF without edits and the rendered report satisfies the four marked components above. See brief pp. 1–2.

### Sprint 5 handoff · 28 November 2026

- Added the direct workbook citation to `final-project.qmd` and specified the 10-point LaTeX article layout to retain the nine-page pagination with Quarto’s default PDF engine. Independently matched all 594 numeric values in the CSV to the Central Bank workbook. Verified the workbook link and the `TTR` DOI.
- Ran `quarto render final-project.qmd --to pdf` in two clean folders containing just the Qmd and CSV. All nine pages matched in extracted text and rendered pixels. Inspected code, tables, five figures, and explanatory text in all three parts. The Qmd reads the local CSV by filename and uses no magrittr pipes.
- Verified with Quarto 1.10.20, LuaLaTeX from TeX Live 2026, R 4.5.3, `knitr` 1.52, `rmarkdown` 2.32, `purrr` 1.2.2, and `TTR` 0.24.4. The LaTeX installation was used from a temporary folder.
- Assembled the [Quarto source](submission-draft/final-project.qmd), [PDF](submission-draft/final-project.pdf), and [CSV](submission-draft/irish-investment-fund-holdings.csv) in `submission-draft/`. The workspace PDF and the packaged PDF are copies of the verified clean render.
- The technical checks are complete. The remaining submission decision is whether `TTR` was taught in this module or used in a previous module. Part 2 still carries its provisional note. After resolving eligibility, render again and refresh the packaged Qmd and PDF.

## Prompt for the next chat

> Read SPRINTS.md and the assignment brief in this folder. Resume the active draft from its handoff near the top of SPRINTS.md. Record decisions and the next open task there so another chat can resume.
