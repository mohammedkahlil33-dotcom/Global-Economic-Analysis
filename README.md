## Global Economic Analysis 

An end-to-end data analytics project designed to clean, process, and visualize international development indicators from the World Bank using **R** and **R Markdown**.

# Project Overview
This project investigates the macro-relationship between a country's economic strength (**GDP per Capita**) and its **Total Population scale** using datasets obtained from the **World Bank** for the year 2021.

## Tech Stack & Libraries
1- Language:R
2- Environment:RMarkdown / Posit Cloud
3- Libraries used:
  - `tidyverse` (Data manipulation & visualization)
  - `WDI` (World Bank Development Indicators API client)
  - `ggplot2` (Statistical data visualization)

# Data Pipeline Workflow
1. Data Acquisition:Fetching indicators directly from the World Bank (`NY.GDP.PCAP.CD` for GDP per capita and `SP.POP.TOTL` for population).
2. Data Wrangling:
   - Cleaning and filtering global/regional aggregates (e.g., "World", "High Income") to focus strictly on country-level records.
   - Handling missing values using `drop_na()`.
   - Merging datasets securely via `inner_join()`.
3. Data Visualization: Creating a log-scaled scatter plot with a linear regression trendline to track national wealth against population density without text clutter.

# Project Structure
- `Mohammed-khalil.Rmd`: The dynamic R Markdown source file containing the documented code.
- `Mohammed-khalil.html`: The fully rendered, production-ready HTML report summary.

# Insight 
The final visualization demonstrates the empirical distribution of global wealth and effectively reveals the correlation baseline between a nation's population size and its average citizen's financial output.
