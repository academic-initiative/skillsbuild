![Build a United Nations Precipitation Data Dashboard with IBM Bob](images/ai-in-data-precipitation-title.png "Build a United Nations Precipitation Data Dashboard with IBM Bob")

## Lab overview

Turn raw global environmental data into an interactive, multi-view web dashboard without manual coding. The dashboard turns a data set into something you can explore, not just read. Interactive filters, sorting, and charts let you spot patterns without writing queries or manually scanning the data. 

Learn how to use Generative AI with the following tools to build an interactive precipitation data dashboard that explores historical annual precipitation:

- **Python**: A high-level, general-purpose programming language known for its readable syntax and extensive ecosystem of libraries. It's widely used for data analysis, automation, web development, and machine learning.

- **Panel (HoloViz)**: An open-source Python library in the HoloViz ecosystem for building interactive web apps and dashboards. It works with plotting libraries such as Matplotlib, Bokeh, and Plotly, and it runs in notebooks or as standalone servers.

- **pandas**: An open-source Python library for data manipulation and analysis. It provides the DataFrame structure for loading, cleaning, filtering, aggregating, and transforming tabular data.

- **NumPy**: An open-source Python library used in this lab to calculate a linear trend slope with `numpy.polyfit`.

- **Matplotlib**: A Python plotting library for creating static, animated, and interactive visualizations such as line charts, bar charts, histograms, and scatter plots. It is the foundation for many other Python visualization tools.

Along the way, you'll direct IBM Bob with prompts, inspect its output, test the generated code, and decide what to revise.

In this lab, you build a modular Python web application that parses historical UN data, calculates derived totals and descriptive precipitation trends using linear regression, provides an interactive data table with mutual-exclusion filtering, and renders multi-chart visual analytics in a polished tabbed interface.

![Animated image showing the final application; The Data Explorer tab shows a table with all of the data, and the Charts tab shows 4 charts: Top-5 Line Chart, Top-5 Bar Chart, a country specific annual precipitation bar chart, and preciptation trends line chart.](images/final-app.gif "Animated image showing the final application; The Data Explorer tab shows a table with all of the data, and the Charts tab shows 4 charts: Top-5 Line Chart, Top-5 Bar Chart, a country specific annual precipitation bar chart, and preciptation trends line chart.")

***

## Learning objectives

After completing this lab, you should be able to:

- Use IBM Bob to build a multi-module interactive data dashboard.
- Interpret dataset characteristics and statistical summaries produced during AI-assisted development

***

## About this lab

In this lab, you build an interactive data dashboard to explore historical annual precipitation data from the United Nations. The dataset covers 125 countries and territories between 2001 and 2023, measured in million cubic meters. The following chart shows the flow for this application: 

```mermaid
flowchart TD
    accTitle: Dashboard implmentation flow: Flow diagram showing data.py supplying processed data to charts.py, explorer.py, and app.py; charts.py and explorer.py supply components to app.py.
    accDescr {
        Flow diagram showing data.py supplying processed data to charts.py, explorer.py, and app.py; charts.py and explorer.py supply components to app.py.
    }
    Data[data.py<br/>Data loading and computations] --> Charts[charts.py<br/>Pure chart-builder functions]
    Data --> Explorer[explorer.py<br/>Explorer tab component and widgets]
    Data --> App[app.py<br/>Main entry point and layout assembly]
    Charts --> App
    Explorer --> App
```

The application is structured into four clean modules (`data.py`, `charts.py`, `explorer.py`, and `app.py`) and features a two-tab interface:

- **Data Explorer Tab:**
  - An interactive, reactive data table with country search and numeric formatting.
  - Sorting and column-filtering controls with mutual-exclusion logic.
  - A toggle to filter countries with a negative precipitation trend.
  - A collapsed summary statistics card surfacing key dataset findings and ranked top-5 totals.
- **Charts Tab:**
  - Top-5 multi-line chart comparing precipitation trends over time.
  - Top-5 percentage share bar chart with an aggregate "Other" bar.
  - A dynamic country selector dropdown.
  - A reactive single-country annual precipitation bar chart.
  - A reactive single-country trend scatter plot with an overlay of a linear best-fit line.

Throughout the lab, you'll guide IBM Bob with clear instructions and specific requirements. IBM Bob generates the code, letting you focus on data insights and application requirements.

**Note:** Bob dynamically responds to prompts; therefore, your application may look slightly different from the screen images shown in this lab. Prompt Bob to make additional changes based on your preferences for features and styling.

**Caution:** Do not enter personal information, confidential business information, credentials, access tokens, or data that you do not have permission to use. Use only the provided public dataset.

***

## About the dataset

This lab uses historical annual precipitation data (`Precipitation-2023.csv`) published by the [United Nations Statistics Division - UNdata](https://data.un.org/). **Tip:** Right-click the link, and open the page in a new tab.

According to the dataset, the columns include:
- **Country or Area:** Name of the country or territory (125 total).
- **2001 to 2023:** Annual precipitation measurements in million cubic meters (blank cells, and one value of `0.0`, represent missing data).

The prompt in [Task 3](#task03) instructs Bob to handle blank cells and values of `0.0` as missing data rather than zero precipitation.

![Animated image showing the rows and columns of the dataset](images/dataset.gif "Animated image showing the rows and columns of the dataset")
***

## Estimated time

**60 minutes**

***

## Prerequisites

**Tip:** Right-click the following link, and open the pages in a new tab.

Complete the prerequisite tasks of [Get started with IBM Bob](../../ai-in-sports/get-started-with-ibm-bob.md)


***

<a name="top"></a>

## Contents

- [Task 1: Set up the project](#task01)
- [Task 2: Create the shell application](#task02)
- [Task 3: Build the data module](#task03)
- [Task 4: Build the Data Explorer tab](#task04)
- [Task 5: Build the charts module](#task05)
- [Task 6: Assemble the Charts tab](#task06)
- [Task 7: Apply final styling and polish](#task07)
- [Summary](#summary)
- [Additional resources](#additional-resources)

***

<!--
# Preview the tutorial

Watch the following video to see a preview of the steps in this tutorial.

**Note:** Some user interface elements in the video might look different from your IBM Bob environment.

**Tip:** Right-click the following thumbnail image, and open the video in a new tab.

<a href="https://video.ibm.com/embed/channel/23669513/video/ai-in-data-precipitation">![Video preview of tutorial](images/video-thumbnail-ai-in-data-precipitation.png "Video preview of tutorial")</a>

Right-click the link to view the [video transcript](ai-in-data-precipitation-video-transcript.md).

***
-->

<a name="task01"></a>

## Task 1: Set up the project

In this task, you will set up the project:

- Create a project folder and place the `Precipitation-2023.csv` data file in it.
- Verify and install the following core Python libraries.

Don't worry if you don't have these packages installed yet. IBM Bob will help you check and install them in an isolated virtual environment!

## Task 1a: Set up the project folder and data

Follow these steps to create the lab directory and save the dataset:

1. In Bob, open the terminal window: click **Terminal > New Terminal**.
1. In the terminal, change directory to the parent folder where you want to create the project.
1. Create a dedicated directory for your project:

   ```bash
   mkdir ai-in-data-precipitation
   cd ai-in-data-precipitation
   ```

1. Download [Precipitation-2023.csv](Precipitation-2023.csv) from the GitHub repository, and store the file in the `ai-in-data-precipitation` folder. **Tip:** Right-click the link, and open the page in a new tab.

1. Open the project folder in IBM Bob:
   1. Click **File > Open Folder**.
   2. Navigate to the **ai-in-data-precipitation** folder.
   3. Click **Open**.

**Result:** The project folder `ai-in-data-precipitation` contains `Precipitation-2023.csv` at its root.

## Task 1b: Set up the environment

The project-local virtual environment reduces dependency conflicts with other Python projects.

Follow these steps to install the required tools using IBM Bob:

1. In the Bob chat side panel, select **Agent** mode.

   <img src="images/bob-panel-agent.png" alt="Image of Bob Chat panel showing the Mode Selector menu open" title="Image of Bob Chat panel showing the Mode Selector menu open" width="50%">

1. In the Bob chat panel, copy and paste the following prompt:

   ### What this prompt does
   Before you build the solution, you need a working Python environment with the correct libraries and folder structure. With this prompt, IBM Bob creates the project configuration files, installs the required dependencies into an isolated virtual environment, and confirms the source data file is in place.

   ### How it works
   Python's built-in `venv` module creates a project-local environment so dependencies do not conflict with other projects. Bob installs the libraries into that environment and runs an import test to prove all packages load cleanly before any application code is written.

   ### How this prompt is structured
   The prompt opens with the *context*: you are setting up a Python project for an interactive precipitation data dashboard. It then lists the *requested files*: a `requirements.txt` file that names `panel`, `pandas`, `numpy`, and `matplotlib` (one per line, with no pinned versions), and a `.gitignore` file that ignores the `.venv/` directory. The *technical constraints* are Python 3.9 or higher, a project-local virtual environment named `.venv`, and a `Precipitation-2023.csv` file that must stay in the project root and must not be moved or renamed. The *sequence* is explicit and ordered: check the Python version, create the virtual environment, activate it, confirm that the active environment path ends in `.venv`, install the dependencies, and run the import test. Bob then confirms that the data file is present. The *acceptance criteria* state that the phase is complete only when the import command prints `OK` and `Precipitation-2023.csv` is confirmed present. The *verification* is the `python -c "import pandas, numpy, matplotlib, panel; print('OK')"` command, which gives observable evidence that every package loads cleanly. The “Do not create any Python source files yet” instruction intentionally limits the scope, while the import command provides observable evidence of completion.

   ```text
   I need help setting up a Python project to build an interactive precipitation data dashboard.

   Create the following in the current working directory:

   1. A `requirements.txt` file listing these four packages, one per line, with no pinned versions:
      panel
      pandas
      numpy
      matplotlib

   2. A `.gitignore` file that ignores the `.venv/` directory.

   Then run the following shell commands in order:
   - `python --version` — confirm Python 3.9 or higher is installed.
   - `python -m venv .venv` — create a virtual environment in the project root.
   -  macOS/Linux: `source .venv/bin/activate`
      Windows PowerShell: `.venv\Scripts\Activate.ps1`
      Windows Command Prompt: `.venv\Scripts\activate.bat` Then run `python -c "import sys; print(sys.prefix)"` and confirm that the path ends in .venv.
   - `pip install -r requirements.txt` — install all dependencies.
   - `python -c "import pandas, numpy, matplotlib, panel; print('OK')"` — verify all packages import cleanly.

   Finally, confirm that `Precipitation-2023.csv` is present in the project root. This file is the data source for the entire project and must not be moved or renamed.

   Do not create any Python source files yet. This phase is complete when the verification command prints `OK` and `Precipitation-2023.csv` is confirmed present.
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts. If you'd prefer less prompting for permissions, click **Approve for task**.

### What Bob does

Bob completes the following tasks based on the prompt:

- Creates a `requirements.txt` file specifying `panel`, `pandas`, `numpy`, and `matplotlib`.
- Creates a `.gitignore` file configured to ignore the `.venv/` folder.
- Creates and activates a project-local virtual environment (`.venv`).
- Installs all dependencies and executes an import test to confirm they load cleanly.
- Verifies that `Precipitation-2023.csv` exists in the project root.

The following image shows the verified project setup:

<img src="images/folder-setup.png" alt="Image shows the folder setup in the Explorer panel" title="Image shows the folder setup in the Explorer panel">

[Back to the top](#top)

***

<a name="task02"></a>

## Task 2: Create the shell application

A runnable application frame gives you something to see and test from the very beginning. Defining the page title and tab structure first sets the layout that later work builds on. Each later task then shows up immediately in the browser, so you can catch mistakes early.

In this task, you create the main application entry point (`app.py`). It establishes the initial page structure with a main title and two tabs ("Data Explorer" and "Charts") containing placeholder content, establishing a runnable application shell for all subsequent modules.

Follow these steps to build the application shell:

1. Copy and paste the following prompt into Bob's chat panel:

   ### What this prompt does
   Before adding data or charts, you establish a runnable application frame. With this prompt, IBM Bob creates the main entry point that defines the page layout, tab structure, and the title that users will see every time the dashboard loads.

   ### How it works
   Panel's `pn.Tabs` component provides the two-tab shell, and calling `.servable()` on the top-level layout registers it with the Panel server so it can be served immediately in a browser. This gives you a live, working application skeleton from the very first run.

   ```text
   In this phase, create `app.py` in the project root. 
   This is the shell of the dashboard. 
   It should serve immediately and show the page structure, but the tabs will contain placeholder text for now. 
   Content will be added in later phases.

   Build the file as follows:

   1. Import `panel as pn`.

   2. Call `pn.extension()` near the top of the file to initialise Panel. Use a modern design: `pn.extension(design="bootstrap")`.

   3. Create two placeholder tab contents:
      - A `pn.pane.Markdown` with the text "Data Explorer coming soon." for the Data Explorer tab.
      - A `pn.pane.Markdown` with the text "Charts coming soon." for the Charts tab.

   4. Build a `pn.Tabs` layout with two tabs:
      - ("Data Explorer", the Data Explorer placeholder)
      - ("Charts", the Charts placeholder)

   5. Wrap the `pn.Tabs` in a `pn.Column` containing:
      - A Markdown heading: "# United Nations Precipitation Data Dashboard (2001–2023)" as the first element
      - The `pn.Tabs` as the second element

   6. Call `.servable()` on the top-level `pn.Column`.

   After writing the file, check for syntax errors by running:
     python -c "import app"

   Start the server with `panel serve app.py` and confirm it starts without errors and prints a local URL. Then stop the server. Do not try to open a browser.

   This should be complete silently with no errors.
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts.

## What Bob does

Bob completes the following tasks based on the prompt:

- Imports `panel as pn` and initializes Panel with `pn.extension(design="bootstrap")` for a modern design.
- Creates placeholder Markdown panes for both the Data Explorer and Charts views.
- Builds a `pn.Tabs` layout containing the two tab views.
- Assembles a top-level `pn.Column` with the main dashboard header and calls `.servable()`.
- Verifies that `import app` executes without errors.
- Starts the server with `panel serve app.py` to confirm that it prints a local URL, and then stops it.

## Explore the application

1. In the terminal window, start the Panel development server:

   ```bash
   panel serve app.py --autoreload
   ```

1. Open a browser window, and go to the served dashboard URL (typically `http://localhost:5006/app`).

1. Explore the application shell:
   - Notice the main header: *United Nations Precipitation Data Dashboard (2001–2023)*.
   - Click between the **Data Explorer** and **Charts** tabs to verify that both placeholder messages appear.

The following image shows the running application shell:

<kbd><img src="images/shell-app.png" alt="Image shows the shell application with title and two placeholder tabs" title="Image shows the shell application with title and two placeholder tabs"></kbd>

[Back to the top](#top)

***

<a name="task03"></a>

## Task 3: Build the data module

Putting data loading, totals, and trend calculations in a single module means the logic exists in one place and never gets duplicated. The user interface components can then use clean, ready-to-use data without parsing the CSV themselves. The module also adds a total and a trend slope for each country, and it treats blank cells and 0.0 values as missing data, so the calculations distinguish missing values from reported zero precipitation.

In this task, you prompt Bob to create `data.py` to centralize all data loading, row-wise aggregation, linear trend slope computation, and summary helper functions so that UI components never perform raw CSV parsing.

Follow these steps to build the data processing module:

1. Copy and paste the following prompt into Bob's chat panel:

   ### What this prompt does
   You need the raw CSV data loaded, enriched, and available to every other module before you can build the UI. With this prompt, IBM Bob creates the centralized data layer that all tabs and charts will import, so data processing logic lives in one place and is never duplicated. Bob loads the data once, and the helper functions work from that loaded DataFrame instead of reading the CSV again.
   
   **Note:** The slope is the estimated annual change in reported precipitation, measured in million cubic meters per year. It is a descriptive linear trend for this dataset, not proof of climate change or a statistically significant trend.

   **Note:** `SUM` is a *reported total*: it adds up only the years that have a value, so a country with missing years has a smaller total than it would with complete records. The `VALID_YEAR_COUNT` column shows how many of the 23 years each total is based on. In this dataset, 81 of the 125 countries and territories are missing at least one year, so always read `SUM` alongside `VALID_YEAR_COUNT`. For example, Brazil's total is based on only 9 years, so it is probably understated compared with a country that has all 23. A country with no valid years at all, such as Bolivia, has a `SUM` of `NaN` (shown as — in the table) rather than 0.0.

   ### How it works
   pandas reads the CSV into a DataFrame and indexes it by country name. A shared `YEAR_COLS` list defines the 23 year columns in one place. pandas adds a `SUM` column (the reported total of the years that have a value) and a `VALID_YEAR_COUNT` column (how many years each total is based on). NumPy's `polyfit` function calculates a linear regression slope for each country's precipitation values over time, treating years with a blank or `0.0` value as missing data to keep the trend calculation accurate. The helper functions `get_countries(df)`, `get_negative_trend_countries(df)`, `get_top5_countries(df)`, and `get_country_summary(df, country)` take the DataFrame that `load_data()` returns, so none of them reload the CSV.

   ```text
   In this phase, create `data.py` in the project root.

   The data comes from `Precipitation-2023.csv`, which contains historical annual precipitation measurements 
   (in million cubic meters) reported to the United Nations. It has 125 rows; one per country or territory; 
   and 24 columns: "Country or Area" plus one column for each of these years: 2001, 2002, 2003, 2004, 2005, 
   2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023.
   Blank cells and values of 0.0 in the year columns represent missing data, not actual zero precipitation.

   `data.py` must contain the following:

   1. A function `load_data(path="Precipitation-2023.csv")` that:
      - Reads the CSV into a pandas DataFrame using `pandas.read_csv`.
      - Sets the "Country or Area" column as the DataFrame index and removes it from the data columns.
      - Computes a "SUM" column containing the reported total across the 23 year columns only (use
        `df[YEAR_COLS].where(df[YEAR_COLS] > 0).sum(axis=1, min_count=1)` so that derived columns added later are not
        included). Blank cells and values of 0.0 are treated as missing, so SUM covers only the years with valid data,
        and a row with no valid values gets NaN instead of 0.0.
      - Computes a "VALID_YEAR_COUNT" integer column containing the number of year columns in each row whose value is greater than 0.0 (use `(df[YEAR_COLS] > 0.0).sum(axis=1)`). Do not change or replace any values in the year columns.
      - Computes a "TREND" column using a helper function called `compute_slope`. For each row, `compute_slope` should:
        - Filter the row to only include year columns where the value is greater than 0.0 (excluding missing data).
        - If fewer than 2 valid values remain, return `numpy.nan`.
        - Otherwise, call `numpy.polyfit` with the years cast to integers as x-values and the precipitation 
          values as y-values, using degree 1, and return the slope (the first element of the result).
      - Returns the fully enriched DataFrame.

   2. A module-level constant `YEAR_COLS = [str(year) for year in range(2001, 2024)]`, and a function `get_years()` that returns `YEAR_COLS.copy()`. 
   The list must contain the 23 year column names as strings, from '2001' through '2023'. Use `YEAR_COLS` wherever the year columns are needed, including in `load_data()` and `compute_slope`.

   3. A function `get_countries(df)` that takes the enriched DataFrame returned by `load_data()` and returns a sorted list of all country and territory
   names from the DataFrame index.

   4. A function `get_negative_trend_countries(df)` that takes the enriched DataFrame returned by `load_data()` and returns a sorted list of country
   names where the TREND value is less than 0.0.

   5. A function `get_top5_countries(df)` that takes the enriched DataFrame returned by `load_data()` and returns a list of the 5 country names with
   the highest SUM values, ordered from highest to lowest.

   6. A function `get_country_summary(df, country)` that takes the enriched DataFrame returned by `load_data()` and a country name, 
   and returns a plain-text sentence summarizing that country from its SUM, VALID_YEAR_COUNT, and TREND values. 
   Later phases use it as the text alternative for charts.
   The number of missing years is 23 minus VALID_YEAR_COUNT. Format it exactly like this, with thousands separators and no decimals:
      - Normal case: "{country}: {n} of 23 years have valid data ({missing} missing). Reported total: {SUM} million cubic meters. Descriptive slope: {TREND} million cubic meters per year."
      - If TREND is NaN (fewer than 2 valid years), end with "Descriptive slope: not available (fewer than 2 valid years)." instead.
      - If VALID_YEAR_COUNT is 0: "{country}: no valid data in any of the 23 years."

   The four helper functions in items 3–6 must not call `load_data()` or read the CSV themselves. 
   They work only with the DataFrame passed to them.

   After writing the file, verify it works by running:
     python -c "
     import data
     df = data.load_data()
     print(df.shape)
     print(df[['SUM','VALID_YEAR_COUNT','TREND']].head())
     print('Countries with missing years:', int((df['VALID_YEAR_COUNT'] < 23).sum()))
     print('Negative trend count:', len(data.get_negative_trend_countries(df)))
     print('Top 5:', data.get_top5_countries(df))
     bolivia = df.loc['Bolivia (Plurinational State of)']
     print('Bolivia SUM:', bolivia['SUM'], 'VALID_YEAR_COUNT:', bolivia['VALID_YEAR_COUNT'])
     print(data.get_country_summary(df, 'Germany'))
     print(data.get_country_summary(df, 'Bolivia (Plurinational State of)'))
     "
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts.

## What Bob does

Bob creates `data.py` with the following functionality:

- `load_data()` loads `Precipitation-2023.csv`, indexes by `Country or Area`, calculates row-wise reported totals (`SUM`, which is `NaN` when a country has no valid years) and the number of years with valid data (`VALID_YEAR_COUNT`), and derives linear trend slopes (`TREND`) via `numpy.polyfit` while ignoring blank and `0.0` missing data values. It defines the shared `YEAR_COLS` constant and uses it for all year-column calculations.
- `get_years()` returns a copy of `YEAR_COLS`, the 23 year column labels as an ordered list.
- `get_countries(df)` takes the DataFrame from `load_data()` and returns an alphabetical list of all 125 country and territory names.
- `get_negative_trend_countries(df)` takes the same DataFrame and returns all 61 countries exhibiting a negative slope (`TREND < 0.0`).
- `get_top5_countries(df)` takes the same DataFrame and ranks the top-5 countries by reported total (`SUM`), starting with the Russian Federation.
- `get_country_summary(df, country)` takes the same DataFrame and a country name, and returns a plain-text summary of that country's valid years, missing years, reported total, and descriptive slope. Later tasks use it as chart alt text. For a country with no valid years, such as Bolivia, it returns a "no valid data" sentence.
- None of the helper functions call `load_data()` or read the CSV themselves.

## Verify the results

1. Check Bob's terminal output from the verification script. Confirm that:
   - The DataFrame shape is `(125, 26)` (23 year columns + `SUM` + `VALID_YEAR_COUNT` + `TREND`).
   - The count of countries with missing years equals `81`. The remaining 44 countries have all 23 years.
     **Note:** Nearly all missing years are blank cells in the CSV, and only one is a `0.0` value. Pandas reads blank cells as `NaN`, and the `> 0.0` test in `VALID_YEAR_COUNT` excludes both. Because `SUM` adds only the valid years, it favors countries with more complete records, so the top-5 ranking reflects reporting coverage as well as precipitation. The next step asks Bob to evaluate this.
   - The negative trend count equals `61`.
   - The top-5 list outputs: `['Russian Federation', 'China', 'Brazil', 'Australia', 'Indonesia']`.
   - The Bolivia line shows a `SUM` of `nan` and a `VALID_YEAR_COUNT` of `0`.
   - The last two lines print the summary sentence for Germany and the "no valid data in any of the 23 years" sentence for Bolivia.
1. Review the `SUM` column to determine if it accurately represents data. Prompt Bob for suggestions on alternative methods to handle the missing data:

   ```text
   The function computes a SUM column containing the reported total and a VALID_YEAR_COUNT column showing how many years each total is based on. 
   The SUM method does not normalize for missing years. 
   Explain at least two alternatives, such as mean across valid years and restricting comparisons to countries with a minimum coverage threshold. Create a future-plan.md to record the trade-offs of each approach for future consideration. Do not change the required SUM implementation in this lab.
   ```
1. Review Bob's recommendations for a future implementation plan.

The following image shows the verified data module output:

<img src="images/data-verification.png" alt="Image shows the response from Bob indicating the data frame shape, negative trned count, and top 5 countries" title="Image shows the response from Bob indicating the data frame shape, negative trned count, and top 5 countries">

[Back to the top](#top)

***

<a name="task04"></a>

## Task 4: Build the Data Explorer tab

This tab lets users browse the full dataset on their own terms. They can search for a country, sort or filter by year, and isolate the 61 countries with a negative precipitation trend. The mutual-exclusion logic keeps the controls from conflicting, and the collapsible summary statistics card summarizes the dataset's key findings at a glance.

In this task, you build `explorer.py` to create the Data Explorer tab component. It features an interactive, reactive data table with country search, year-based sorting and filtering with mutual exclusion, negative-trend filtering, and a collapsible dataset summary statistics card. You will then wire `explorer_tab` into `app.py`.

Follow these steps to create and integrate the Data Explorer tab:

1. Copy and paste the following prompt into Bob's chat panel:

   ### What this prompt does
   With the data module in place, you now build the first interactive tab that lets users browse and filter the full dataset. With this prompt, IBM Bob creates the content for the Data Explorer tab, complete with reactive search, sorting, column filtering, and a collapsed summary statistics card, then wires it directly into the running application.

   ### How it works
   Panel's `pn.bind` function connects each widget to the data table so the display updates automatically whenever a user changes a filter or search value. Separate `param.watch` callbacks listen for changes to the two year dropdowns and disable the other one, so the sort and filter dropdowns cannot conflict with each other. This keeps the user interface predictable and consistent.

   **Note:** A function passed to `pn.bind` runs only when a component displays its result. The two dropdown callbacks change widget state and aren't displayed, so they use `param.watch`, which runs the callback every time the widget's value changes.

   ```text
   In this phase, build the Data Explorer tab and wire it into the app.

   This tab lets users interactively browse all 125 countries in a filterable, full-width data table. 
   A collapsed statistics card above the table surfaces key findings from the data analysis without taking up space.

   Step 1 — Create `explorer.py` in the project root.

   `explorer.py` must build and expose a single Panel object called `explorer_tab` that represents the full content of the Data Explorer tab. Build it as follows:

   1. Import `panel as pn`, then import `data` from the local module.

   2. Load the data once at module level: `df = data.load_data()`.

   3. Define a function `data_table(country_search, sort_year, year_filter, negative_only)` inside `explorer.py`:
      - `country_search` is a string. Filter rows where the index (country name) contains this value (case-insensitive, literal match rather than regex). Skip the filter if the string is empty.
      - `negative_only` is a boolean. When True, filter the DataFrame to only include rows where TREND < 0.0.
      - `year_filter` is a string. If it is not empty, keep only that year column plus SUM, VALID_YEAR_COUNT, and TREND in the displayed table; if empty, show all columns.
      - `sort_year` is a string. If it is not empty, sort the resulting DataFrame by that year column in descending order.
      - Return a `pn.pane.DataFrame` pane with `sizing_mode="stretch_width"` showing the filtered/sorted DataFrame. Use the `float_format` parameter with `lambda x: f"{x:,.2f}"` so numeric values show thousands separators (commas) and 2 decimal places. Set `na_rep="—"` so missing values (NaN) display as an em dash instead of "NaN".

   4. Create a country search field using `pn.widgets.TextInput` with:
      - name set to "Search country"
      - value set to "" (empty by default)

   5. Create a sort by year dropdown using `pn.widgets.Select` with:
      - name set to "Sort by year"
      - options set to a list containing an empty string "" (meaning "no sort") followed by all year column names from `data.get_years()`
      - value set to "" (no sort by default)

   6. Create a year filter dropdown using `pn.widgets.Select` with:
      - name set to "Filter by year"
      - options set to a list containing an empty string "" (meaning "all years") followed by all year column names from `data.get_years()`
      - value set to "" (show all years by default)

   7. Wire up mutual exclusion between the two year dropdowns so that selecting a year in one disables the other:
      - Define a function `update_filter_disabled(event)` that sets `year_filter_widget.disabled = (event.new != "")`. Register it with `sort_year_widget.param.watch(update_filter_disabled, "value")`.
      - Define a function `update_sort_disabled(event)` that sets `sort_year_widget.disabled = (event.new != "")`. Register it with `year_filter_widget.param.watch(update_sort_disabled, "value")`.
      - Do not use `pn.bind` for these two callbacks, and do not add them to the layout. They only change widget state.

   8. Create a filter checkbox using `pn.widgets.Checkbox` with:
      - name set to "Show only negative-trend countries"
      - value set to False

   9. Use `pn.bind` to wire `data_table` to all four widgets (country search, sort by year, year filter, and the checkbox) 
   so the table re-renders whenever any widget changes. Wrap the bound function with 
   `pn.panel(..., sizing_mode="stretch_width")` and assign the result to a module-level variable called `table`.

   10. Build a statistics summary as a `pn.pane.Markdown` pane. 
   Compute these values once at module level from `data.get_negative_trend_countries(df)` and `data.
   get_top5_countries(df)`, and format them into a Markdown string with these sections:
      - "## Dataset Summary"
      - "**Total countries and territories:** {len(df)}"
      - "**Countries with negative precipitation trend:** {count}"
      - "## Top 5 Countries by Reported Total Precipitation" followed by a numbered list of the 5 country names
      Then place the pane inside a `pn.Card` called `summary_card` with `title="Summary statistics (click to expand)"`, `collapsed=True`, and `sizing_mode="stretch_width"`.

   11. Assemble the tab content as a `pn.Column` with `sizing_mode="stretch_width"` containing, in order:
      - A Markdown heading: "## Data Explorer"
      - A `pn.Row` with the country search field, the sort by year dropdown, the year filter dropdown, and the filter checkbox
      - The `summary_card`
      - A pn.Column containing table, with sizing_mode="stretch_width" and styles={"overflow-x": "auto", "width": "100%", "max-width": "100%"} so that the wide table is locked to the page boundaries and scrolls horizontally inside its local frame rather than stretching the parent containers.

   12. Assign this pn.Column to a module-level variable called explorer_tab, and apply styles={"max-width": "100%"} to this Column to prevent any child element from stretching it wider than the viewport.

   Step 2 — Update `app.py` to use `explorer_tab`.

   1. Add `import explorer` to the imports in `app.py`.
   2. Replace the Data Explorer placeholder pn.pane.Markdown with explorer.explorer_tab in the pn.Tabs definition. Instantiate pn.Tabs with sizing_mode="stretch_width", and instantiate the top-level dashboard = pn.Column(...) with sizing_mode="stretch_width" and styles={"max-width": "100%"}. This locks down the entire multi-tab page structure within the browser bounds.
   3. Delete the now-unused `data_explorer_placeholder` variable.

   After making both changes, verify by running:
      python -c "import app"

   This should be complete silently.
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts.

## What Bob does

Bob completes the following tasks based on the prompt:

- Creates `explorer.py` with input widgets for search, sort, column filtering, and negative-trend filtering.
- Implements mutual-exclusion callbacks with `param.watch`, so choosing a sort year disables column filtering, and vice versa. These callbacks only change widget state, so they don't use `pn.bind`.
- Creates a reactive `pn.pane.DataFrame` linked to all controls via `pn.bind`.
- Assembles a static markdown statistics panel with dataset totals and top-5 rankings, computed once at module level from the loaded `df`, and places it in a collapsed `summary_card` above the table.
- Places the table in a column that scrolls horizontally when the table is wider than the page, and applies `max-width` limits so the table can't stretch the page layout.
- Updates `app.py` to import `explorer` and embed `explorer.explorer_tab` into the first tab of `pn.Tabs`, and sets `sizing_mode="stretch_width"` and `max-width` limits on `pn.Tabs` and the top-level column.

## Explore the application

The table on the **Data Explorer** tab gives you a country-by-country view of the full dataset: annual precipitation for each of the 125 countries and territories from 2001 to 2023, in million cubic meters. Two calculated columns add context to the yearly values. **SUM** is the reported total across all valid years, which shows how a country's reported precipitation volume compares with others. It appears as — for a country with no valid years. **VALID_YEAR_COUNT** shows how many of the 23 years that total is based on, so you can tell when a country's total is missing years. **TREND** is the estimated annual change in reported precipitation, in million cubic meters per year, so a negative value means the reported values declined over the period. You can search for a country, sort or filter by a single year, or show only the negative-trend countries. These controls help you spot outliers, compare years, and see which countries are declining. Remember that blank cells (shown as —) and `0.0` values represent missing data, not zero precipitation, and that **TREND** is a descriptive slope for this dataset, not proof of a statistically significant trend.

1. Switch back to your browser (the autoreload server updates automatically).

1. Explore the **Data Explorer** tab:
   - Type a country name (such as `Chile` or `United`) into **Search country** to verify real-time filtering.
   - Select a year in **Sort by year** (such as `2005`) and observe that the table re-orders by that column and **Filter by year** becomes disabled. Clear the selection to re-enable both.
   - Select a year in **Filter by year** (such as `2008`) and observe that other annual columns hide while **Sort by year** is disabled.
   - Check **Show only negative-trend countries** to isolate the 61 countries with negative slope values.
   - Click **Summary statistics (click to expand)** to open the summary card, and review the **Dataset Summary** and **Top 5 Countries by Reported Total Precipitation**.
   - Notice that blank cells in the year columns appear as —. These are missing values, not zero precipitation. Search for `Brazil` and check its **VALID_YEAR_COUNT** to see how many years its **SUM** is based on.

The following image shows the interactive Data Explorer tab:

<kbd><img src="images/data-explorer.png" alt="The Data Explorer tab shows a table with all of the data" title="The Data Explorer tab shows a table with all of the data"></kbd>

[Back to the top](#top)

***

<a name="task05"></a>

## Task 5: Build the charts module

Charts show patterns, such as long-term changes and each country's share of the total, that are hard to see in a table of numbers. Keeping all four chart types in one module of self-contained functions makes them easy to test, reuse, and update on their own. Closing each figure after it's created also stops memory from building up as users interact with the dashboard.

In this task, you prompt Bob to create `charts.py` containing pure chart-generating functions using Matplotlib and Panel. Each function creates an isolated, properly sized figure, wraps it in a `pn.pane.Matplotlib` object, and manages memory cleanly.

Follow these steps to build the charts module:

1. Copy and paste the following prompt into Bob's chat panel:

   ### What this prompt does
   The Data Explorer tab provides tables and filters, but charts reveal patterns that numbers alone can miss. With this prompt, IBM Bob builds a dedicated chart library of four pure functions; each producing a self-contained, properly sized visualization ready to be dropped into the Charts tab.

   ### How it works
   Matplotlib generates each figure in isolation, and Panel's `pn.pane.Matplotlib` wrapper makes each figure renderable inside the dashboard. Calling `plt.close(fig)` after each wrap prevents figures from accumulating in memory as users interact with country dropdowns and filters. If a country has fewer than two valid data points, the trend function returns a text message pane instead of a chart. The Charts tab isn't built until Task 6, so you verify these functions in the terminal for now.

   ```text
   The previous phases created `app.py`, `data.py`, and `explorer.py`. In this phase, create `charts.py` in the project root.

   `charts.py` builds all four charts used in the dashboard. Each chart function must:
   - Create a new matplotlib figure using `fig, ax = plt.subplots(constrained_layout=True)` so figures are fully isolated from each other and sized to fit side-by-side within the browser window without horizontal scrolling.
   - Wrap the figure in a `panel.pane.Matplotlib` object, set its `alt_text` parameter as described for each chart below, and return it. 
   The alt text is generated from the same DataFrame values the chart plots, so it never disagrees with the chart.
   - Call `plt.close(fig)` after wrapping so figures do not accumulate in memory.
   - Ensure all charts have a clean visual appearance, legends, tick markers, and axis labels are all clearly visible and non-overlapping.

   Implement these four functions:

   1. `bar_chart_country(df, country)`
      - Looks up the row for the given country in the DataFrame.
      - Uses only the 23 year columns (not SUM or TREND).
      - Plots a bar chart showing annual precipitation for that country across all available years.
      - Sets the x-axis tick labels to the year names, rotated 90 degrees.
      - Title: "Precipitation of {country} (2001–2023)"
      - X-axis label: "Year"
      - Y-axis label: "Precipitation (million cubic meters)"
      - Alt text: "Bar chart of annual precipitation. " followed by `data.get_country_summary(df, country)` (import `data`).

   2. `line_chart_top5(df)`
      - Finds the 5 countries with the highest reported total precipitation by sorting the SUM column in descending order and taking the first 5 rows.
      - Transposes the 23 year columns so that years are on the x-axis and each country is a separate line.
      - Plots only values greater than 0.0, so blank cells and 0.0 values (missing data) appear as gaps in the line, not as zero precipitation.
      - Plot each country as a line with no markers and include a legend. Label each legend entry with the country name and its VALID_YEAR_COUNT, for example "Brazil (9 of 23 years)", and give the legend the title "Country (valid years)".
      - Title: "Top 5 Countries by Reported Total Precipitation"
      - X-axis label: "Year (gaps in a line = years with no reported value)"
      - Y-axis label: "Precipitation (million cubic meters)"
      - Alt text: "Line chart of annual precipitation for the top 5 countries by reported total. Gaps in a line are years with no reported value. " followed by one short sentence per country, in descending order of SUM, giving the country name, its VALID_YEAR_COUNT out of 23 years, and its SUM in million cubic meters, formatted with thousands separators and no decimals.

   3. `bar_chart_top5_share(df)`
      - Builds a pandas Series from the SUM values of the top 5 countries (sorted by SUM descending).
      - Adds a sixth entry labelled "Other" whose value is the combined SUM of all remaining countries.
      - Converts each value to a percentage of the grand total of all countries (so the six bars add up to 100%).
      - Plots a horizontal bar chart (ax.barh):
        - Countries are listed top to bottom in descending order of share, with "Other" always placed last, whatever its size.
        - Each bar is labelled at its end with its percentage, formatted to 2 decimal places (for example, "12.34%"). To prevent these text labels from being clipped or bleeding outside the right-hand boundary of the chart frame, expand the x-axis limit slightly using ax.set_xlim(0, max(plot_values) * 1.15). This creates a clean 15% safety margin on the right of the longest bar inside the axes frame.
        - X-axis label: "Share of total precipitation (%)". No y-axis label is needed, because the country names are the tick labels.
      - Uses a color-vision-safe palette (for example, matplotlib's "tab10" or the Okabe-Ito colors), and gives "Other" a neutral gray so it stands apart from the countries. Do not rely on color alone: add hatch patterns to the bars.
      - Title: "Share of Total Precipitation, 2001–2023"
      - Alt text: "Horizontal bar chart of each top 5 country's share of total reported precipitation, plus all other countries combined. " followed by each bar's label and percentage, in the order shown, formatted to 2 decimal places.
      - Returns the figure as a pn.pane.Matplotlib pane (closing the figure afterward), the same as the other chart functions.

   4. `trend_chart_country(df, country)`
      - Looks up the row for the given country in the DataFrame, using only the 23 year columns.
      - Keeps only values greater than 0.0, which excludes both 0.0 values and blank (NaN) cells (missing data).
      - If fewer than 2 valid data points remain, returns a `panel.pane.Str` pane with the message: "Not enough data to compute a trend for {country}."
      - Otherwise, fits a straight line through the valid data points using `numpy.polyfit` with the years as integers for the x-axis and degree 1.
      - Plots the valid data points as dots ('.') and the fitted line as a solid line ('-') in a color such as dark blue or charcoal and label it “Linear fit”.
      - Title: "Precipitation Trend for {country}"
      - X-axis label: "Year"
      - Y-axis label: "Precipitation (million cubic meters)"
      - Alt text: "Scatter plot of valid annual values with a linear fit line. " followed by `data.get_country_summary(df, country)`.

   After writing the file, verify it works by running:
     python -c "
     import data, charts
     df = data.load_data()
     p = charts.bar_chart_country(df, 'Germany')
     print(type(p))
     p2 = charts.line_chart_top5(df)
     print(type(p2))
     p3 = charts.bar_chart_top5_share(df)
     print(type(p3))
     p4 = charts.trend_chart_country(df, 'Germany')
     print(type(p4))
     p5 = charts.trend_chart_country(df, 'Bolivia (Plurinational State of)')
     print(type(p5))
     print(p.alt_text)
     print(p2.alt_text)
     "

     Both lines should print: <class 'panel.pane.plot.Matplotlib'>
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts.

1. If you see an approval request similar to the following image, it is safe to approve the request. Bob is building the application in the background and verifying, through an image, that it builds correctly, and needs approval to access a path outside of the current task workspace.

   <img src="images/caution.png" alt="Caution and request for approval to access a path outside of the current task workspace" title="Caution and request for approval to access a path outside of the current task workspace" width="50%">

## What Bob does

Bob creates `charts.py` containing four charting functions:

- `bar_chart_country()`: Generates an annual bar chart for any selected country with rotated year ticks and alt text summarizing the country's valid years, missing years, reported total, and descriptive slope.
- `line_chart_top5()`: Plots 23-year comparative line trends for the top 5 countries by reported total. Legend entries include each country's valid-year count (for example, "Brazil (9 of 23 years)"), and gaps in a line show years with no reported value.
- `bar_chart_top5_share()`: Calculates global percentage shares for the top 5 countries plus a combined "Other" bar, plotted as a horizontal bar chart. Bars are labelled with their percentages, use a color-vision-safe palette with hatch patterns, and leave a right margin so the labels aren't clipped.
- `trend_chart_country()`: Plots valid data points and fits a regression line in a dark color, with the same country summary as alt text, returning an informative string pane when fewer than 2 valid points exist.
- Sets `alt_text` on every chart pane, generated from the same data the chart plots, so screen readers can announce a text summary.
- Standardizes all plots with `constrained_layout=True` and memory cleanup via `plt.close(fig)`.

## Verify the results

1. Check the verification output in Bob's panel.
1. Confirm the first four test function calls return `<class 'panel.pane.plot.Matplotlib'>`.
1. Confirm the fifth call, for Bolivia, returns `<class 'panel.pane.markup.Str'>`.

   **Note:** Alt text is not shown on screen. It is the text a screen reader announces for each chart image. Bob's output from the last two verification lines is how you check it for now.

   **Note:** You can't see the charts in the browser yet. The Charts tab is still a placeholder until Task 6, so this check only confirms that each function runs and returns a Panel pane. The Bolivia call tests the fallback path: Bolivia has no valid data points, so `trend_chart_country` returns a text message instead of a chart.

The following image shows the verified chart module testing:

<img src="images/charts-verification.png" alt="Image shows the response from Bob indicating that the first four test function calls return <class `panel.pane.plot.Matplotlib`> and the fifth returns <class `panel.pane.markup.Str`>" title="Image shows the response from Bob indicating that the first four test function calls return <class `panel.pane.plot.Matplotlib`> and the fifth returns <class `panel.pane.markup.Str`>">

[Back to the top](#top)

***

<a name="task06"></a>

## Task 6: Assemble the Charts tab

Combining the top-5 overview charts with a country selector lets users move between the global picture and a single country's details in one place. The bar chart and trend chart update immediately when the user picks a new country, so they can compare countries quickly without reloading anything. Loading the dataset once and sharing it across all charts also keeps the dashboard fast and responsive.

In this task, you update `app.py` to replace the Charts tab placeholder with an interactive layout combining static top-5 overview charts with country-specific reactive visualizations.

Follow these steps to wire up the Charts tab:

1. Copy and paste the following prompt into Bob's chat panel:

   ### What this prompt does
   With the chart functions built, you now assemble them into the Charts tab. With this prompt, IBM Bob replaces the placeholder in the second tab with a fully interactive layout combining static top-5 overview charts with a country selector that drives two reactive, country-specific visualizations.

   ### How it works
   Panel's `pn.bind` links the country dropdown widget to the bar chart and trend chart functions so they re-render automatically each time the user selects a different country. The dataset is loaded once at module level in `app.py` and shared across all charts and the country dropdown, so no function reloads the CSV. The two static top-5 charts are created once and stored in `top5_line_chart` and `top5_share_chart`. The chart functions return panes with `sizing_mode="stretch_width"`, each chart is wrapped in its own `pn.Column`, and the top-level column has a `max-width` limit, so the charts scale to fit side by side inside the browser window.

   ```text
   The previous phases created `app.py`, `data.py`, `explorer.py`, and `charts.py`. In this phase, build the Charts tab and wire it into the app.

   Update `app.py` to replace the "Charts coming soon." placeholder with a fully interactive Charts tab. Make the following changes:

   1. Add `import data` and `import charts` to the imports (keep the existing `import explorer`).

   2. Load the data once at module level by calling `data.load_data()` and storing the result in a variable called `df`. Do not reload the CSV inside any function.

   3. Generate the top-5 charts once at module level and store them in variables. Call charts.line_chart_top5(df) and store the result in top5_line_chart. Call charts.bar_chart_top5_share(df) and store the result in top5_share_chart. (Ensure that all four chart functions in charts.py return pn.pane.Matplotlib panes instantiated with sizing_mode="stretch_width". This allows them to scale down proportionally to fit the column layouts.)

   4. Create a dropdown widget using `pn.widgets.Select` with:
      - name set to "Country"
      - options set to the list returned by `data.get_countries(df)`
      - value set to "Germany" as the default selection

   5. Use `pn.bind` to make the bar chart and trend chart reactive:
      - Bind `charts.bar_chart_country` to the `df` variable and the dropdown widget so it re-renders whenever a new country is selected.
      - Bind `charts.trend_chart_country` the same way.

   6. Assemble the Charts tab content as a pn.Column with sizing_mode="stretch_width" and styles={"max-width": "100%"} in this order:

      - A pn.Row with top5_line_col on the left and top5_share_col on the right, with sizing_mode="stretch_width" on the row so both charts share the available width equally. (Wrap both charts, as well as the country bar and trend charts, in their respective pn.Column layouts with titles and summaries, all utilizing sizing_mode="stretch_width")
      - A Markdown subtitle: "Select a country to explore its annual precipitation and trend."
      - The country dropdown widget
      - A pn.Row with the reactive bar chart column on the left and the reactive trend chart column on the right, also with sizing_mode="stretch_width"

   7. Replace the Charts placeholder `pn.pane.Markdown` in the `pn.Tabs` definition with this new Charts column.

   After making these changes, verify by running:
     python -c "import app"

   This should be complete silently.
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts.

## What Bob does

Bob updates `app.py` with the following changes:

- Loads the dataset once at top-level.
- Generates the static top-level overview charts once, storing the Top-5 Line Chart in `top5_line_chart` and the Top-5 Share Bar Chart in `top5_share_chart`.
- Creates a country selector dropdown widget populated with all 125 country names from `data.get_countries(df)`.
- Uses `pn.bind` to wire the single-country bar chart and trend chart dynamically to the dropdown.
- Updates the chart functions in `charts.py` to return `pn.pane.Matplotlib` panes with `sizing_mode="stretch_width"`, so they scale to fit the column layouts.
- Wraps each chart in its own `pn.Column`, including `top5_line_col` and `top5_share_col`.
- Assembles the tab in a two-tier row structure with `sizing_mode="stretch_width"` and a `max-width` limit.
- Replaces the Charts placeholder in `pn.Tabs`.

## Explore the application

The charts on the **Charts** tab turn the table's numbers into patterns. 
- The top-5 line chart compares the five countries with the highest reported totals (the Russian Federation, China, Brazil, Australia, and Indonesia) year by year, so you can see how their reported volumes differ in size and how much they vary from year to year. The legend shows how many of the 23 years each country reported, and a gap in a line marks a year with no reported value, not zero precipitation. Brazil's line has the most gaps because it reported only 9 years.
- The top-5 share bar chart shows how concentrated the totals are: five countries account for about 60% of all reported precipitation, while the other 120 countries and territories together account for about 40%. These shares come from reported totals, so they reflect how many years each country reported as well as how much precipitation it received. For example, Brazil's total is based on only 9 years.
- The country bar chart shows one country's annual values, so you can spot its highest and lowest years and any gaps from missing data.
- The country trend chart fits a straight line through that country's valid years, which shows whether its reported precipitation is rising or falling. For example, Germany's slope is negative, at about −1,700 million cubic meters per year.

Taken together, the dashboard lets you move from the global picture (who reports the most, and how concentrated the total is) to a single country's year-by-year pattern and overall direction. Remember that the trend is a descriptive slope based on reported values, not proof of climate change or a statistically significant trend.

1. Refresh or view your browser window.

1. Navigate to the **Charts** tab:
   - Notice the top static row showing the top-5 line chart and bar chart.
   - In the top-5 line chart, confirm that the legend shows each country's valid-year count (Brazil is "9 of 23 years") and that Brazil's line has visible gaps for the years with no reported value.
   - Use the **Country** dropdown to select different countries (such as `Germany`, `Chile`, or `France`).
   - Observe how the bottom bar chart and linear regression trend chart instantly update.
   - Select `Bolivia (Plurinational State of)` and observe that the trend area shows the message "Not enough data to compute a trend for Bolivia (Plurinational State of)." Bolivia has no valid data points, so the function returns a text message instead of a chart. Its **SUM** on the **Data Explorer** tab is also shown as —.
1. Manually calculate one country’s valid-year count, total of reported values, and slope using a small selected subset. Compare those values with the **VALID_YEAR_COUNT**, **SUM**, and **TREND** columns on the **Data Explorer** tab.
1. Inspect the chart titles, units, missing-value handling, and selected-country behavior.
1. Prompt Bob to make any changes based on your observations.

The following image shows the interactive Charts tab:

<kbd><img src="images/charts-tab.gif" alt="Animated image showing the Charts tab with 4 charts: Top-5 Line Chart, Top-5 Bar Chart, a country specific annual precipitation bar chart, and preciptation trends line chart." title="Animated image showing the Charts tab with 4 charts: Top-5 Line Chart, Top-5 Bar Chart, a country specific annual precipitation bar chart, and preciptation trends line chart."></kbd>

[Back to the top](#top)

***

<a name="task07"></a>

## Task 7: Apply final styling and polish

A descriptive subtitle, a title and summary above each chart, and a paginated table make the dashboard easier to read and more credible. The subtitle states the data source, units, and time span, so viewers understand what they're looking at without further explanation. The chart summaries put each chart's key finding in words, and pagination keeps the table manageable. These finishing touches make the dashboard ready to share with a wider audience.

In this task, you refine `app.py`, `charts.py`, and `explorer.py`. You add a subtitle, move each chart's title out of the image and add a one-sentence summary above it, and paginate the Data Explorer table.

Follow these steps to apply the final changes:

1. Copy and paste the following prompt into Bob's chat panel:

   ### What this prompt does
   The dashboard is fully functional, but clearer presentation makes it more credible and easier to use. With this prompt, IBM Bob adds a descriptive subtitle, places a title and a one-sentence summary above each chart, and limits the Data Explorer table to 25 rows per page with formatted numbers, so the final product looks polished and is ready to share.

   ### How it works
   The subtitle is built with an f-string, so the country count comes from `len(df)`. Removing `ax.set_title(...)` from `charts.py` moves each title out of the image, and `app.py` places a Markdown title and a one-sentence summary above each chart in a `pn.Column`. The summaries are built from the same DataFrame values the charts plot, and for the two country charts, `pn.bind` links the title, summary, and chart to the country dropdown so they update together. A `pn.widgets.Tabulator` with `pagination="local"` shows 25 rows at a time, with next/previous controls and a rows-per-page selector. `NumberFormatter` applies thousands separators and two decimal places, and shows missing values as —.

   **Note:** Tabulator requires the `tabulator` extension, so the prompt adds `"tabulator"` to `pn.extension(...)`. The prompt also avoids Tabulator's `money` formatter, because its `invalidPlaceholder` option does not replace NaN.

   ```text
   The dashboard is functionally complete. In this phase, make three final improvements to `app.py`, `explorer.py` and `charts.py`.

   1. Add a Markdown subtitle in `app.py`, below the page title heading and above the `pn.Tabs`:
      "The dashboard explores historical annual precipitation data from the United Nations for {len(df)} countries and territories, measured in million cubic meters, covering the years 2001–2023. Source: UNdata."
      Build the string with an f-string so the country count comes from `len(df)` and stays in sync with the data. `df` must be defined before the subtitle is created.

   2. Show each chart's title and a one-sentence text summary above the chart, with the summary directly under the title.
      - In `charts.py`, remove the `ax.set_title(...)` call from the four chart functions, so titles are no longer drawn inside the image. Keep everything else, including the alt text.
      - In `app.py`, put each chart in a `pn.Column` containing, in order: a `pn.pane.Markdown` title heading (`### ...`), a `pn.pane.Markdown` one-sentence summary, then the chart. Keep the two-chart `pn.Row` layout on each row.
      - Title headings:
         - "Top 5 Countries by Reported Total Precipitation"
         - "Share of Total Precipitation, 2001–2023"
         - "Precipitation of {country} (2001–2023)"
         - "Precipitation Trend for {country}"
      - Build each summary from the same DataFrame values the chart plots, so the text never disagrees with the chart. Use these exact formats:
      - Top-5 line chart: "{country} has the highest reported total, {SUM} million cubic meters." (thousands separators, no decimals)
      - Top-5 share chart: "The top 5 countries together account for {share}% of total reported precipitation." (2 decimal places)
      - Country bar chart: "{country}'s highest valid annual precipitation was {value} million cubic meters in {year}." If the country has no valid data: "{country} has no valid data in any of the 23 years."
      - Country trend chart: "Descriptive slope for {country}: {TREND} million cubic meters per year." (thousands separators, no decimals) If fewer than 2 valid years exist: "A trend for {country} is not available (fewer than 2 valid years)."
      - For the two country charts, bind the title heading, the summary and the chart to `df` and the country dropdown with `pn.bind`, passing each bound function to `pn.pane.Markdown(...)` or to the chart `Column` so they all update together when the country changes.

   3. In `explorer.py`, limit the Data Explorer table to 25 rows per page, with next/previous page controls and a rows-per-page selector.
      - Replace the `pn.pane.DataFrame` returned by `data_table` with a `pn.widgets.Tabulator` using `pagination="local"`, `page_size=25`, `disabled=True` (read-only), `show_index=True` and `sizing_mode="stretch_width"`. Add `"tabulator"` to `pn.extension(...)` in `app.py`.
      - Set the rows-per-page choices to 10, 25, 50 and 100 through `configuration={"paginationSizeSelector": [10, 25, 50, 100]}`.
      - Keep the existing filtering, sorting and year-column logic in `data_table`.
      - Format numbers through Tabulator's `formatters`. Use `from bokeh.models.widgets.tables import NumberFormatter` and `NumberFormatter(format="0,0.00", nan_format="—", text_align="right")` for every column except `VALID_YEAR_COUNT`, so values show thousands separators and 2 decimal places and missing values show as "—" instead of "NaN". Do not use Tabulator's `money` formatter, because its `invalidPlaceholder` option does not replace NaN.

   After making these changes, verify by running:
      python -c "import app"

   Then check in a real browser session that: the table shows 25 rows; the next/previous buttons work; the rows-per-page selector changes the page size; no cell shows "NaN"; each chart has a title and a one-sentence summary above it, in that order; and choosing a country with no valid data (for example "Bolivia (Plurinational State of)") updates the summaries to the "no valid data" and "trend not available" messages.
   ```

1. To confirm permission to complete the tasks, click **Approve once** when prompted by Bob, and follow the prompts.

## What Bob does

Bob updates `app.py`, `charts.py`, and `explorer.py`:

- Inserts a descriptive subtitle in `app.py`, built from `len(df)`, that states the data source, measurement units, and years covered.
- Removes the `ax.set_title(...)` call from the four chart functions in `charts.py`, and keeps the alt text.
- Places a title heading and a one-sentence summary above each chart in `app.py`. For the two country charts, the title, summary, and chart are bound to the country dropdown with `pn.bind`.
- Replaces the table in `explorer.py` with a `pn.widgets.Tabulator` that shows 25 rows per page, with next/previous controls and a rows-per-page selector (10, 25, 50, or 100).
- Formats table numbers with `NumberFormatter`, so values show thousands separators and 2 decimal places, and missing values show as —.
- Adds `"tabulator"` to `pn.extension(...)` in `app.py`.

## Explore the completed application

1. Switch to your browser window to view the final application.

1. Test the full application:
   - Verify that the subtitle appears below the main title.
   - On the **Data Explorer** tab, confirm that the table shows 25 rows, the next/previous buttons work, the rows-per-page selector changes the page size, and missing values show as — and not "NaN".
   - On the **Charts** tab, confirm that each chart has a title and a one-sentence summary above it, in that order.
   - Select `Bolivia (Plurinational State of)` and confirm that the summaries show the "no valid data" and "trend not available" messages.
   - Switch between **Data Explorer** and **Charts** tabs.
   - Test filters, sorting, search, and country trend analysis.
1. Prompt Bob to do a complete and final review of the application.
   - Answer any questions from Bob regarding the intent of the application or technical implementation.
   - Instruct Bob to make the suggested changes or to create a plan for the next implementation phase.

The following image shows the completed Data Explorer and Charts tabs:

![Animated image showing the final application; The Data Explorer tab shows a table with all of the data, and the Charts tab shows 4 charts: Top-5 Line Chart, Top-5 Bar Chart, a country specific annual precipitation bar chart, and preciptation trends line chart.](images/final-app.gif "Animated image showing the final application; The Data Explorer tab shows a table with all of the data, and the Charts tab shows 4 charts: Top-5 Line Chart, Top-5 Bar Chart, a country specific annual precipitation bar chart, and preciptation trends line chart.")

**Note:** When you are done exploring, switch to your terminal window and press `CTRL+C` to stop the Panel server.

[Back to the top](#top)

***

<a name="summary"></a>

## Summary

In this lab, you built an interactive, modular data dashboard that explores United Nations precipitation data across 125 countries and territories. Using IBM Bob, you implemented data pre-processing, linear trend modeling, mutual-exclusion filtering, and dynamic multi-view charts without manual coding.

### What you learned

Now that you have completed this lab, you should be able to:

- Use IBM Bob to build a multi-module interactive data dashboard.
- Interpret dataset characteristics and statistical summaries produced during AI-assisted development

[Back to the top](#top)

<a name="additional-resources"></a>

## Additional resources

- [IBM Bob documentation](https://bob.ibm.com/docs)
- [Panel (HoloViz) documentation](https://panel.holoviz.org/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [Matplotlib documentation](https://matplotlib.org/stable/contents.html)
- [UNdata - United Nations Statistics Division](https://data.un.org/)
