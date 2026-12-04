# Hi, I'm Izza 👋

I'm a **Data Science student at Mount Royal University** in Calgary. I like building small, useful tools with Python and turning messy data into something people can act on.

🔍 **Currently:** looking for internship opportunities in data science and related fields

📫 **Reach me:** ixxaansar@gmail.com · [LinkedIn](https://www.linkedin.com/in/izza-ansar/)

---

## 🛠️ Projects

### 🏗️ [Calgary Building Permits: Power BI Report](https://github.com/iizzaa/calgary-building-permits-powerbi)
A 5-page Power BI report on ten years of City of Calgary open data: 222,813 building permits, $63.6B in estimated construction and 168K housing units. It covers housing supply, where the city is growing, how long permits take to issue, and where construction money goes. Built on a star schema with a role-playing date table and 40+ DAX measures, including like-for-like year-over-year for a partial year. Key findings: housing units grew 2.5× from 2016 to 2024, and permits now take 2–3× longer to issue than before 2020.
`Power BI` `DAX` `Power Query` `Data modelling` `Python` `pandas`

<a href="https://github.com/iizzaa/calgary-building-permits-powerbi"><img src="https://raw.githubusercontent.com/iizzaa/calgary-building-permits-powerbi/main/screenshots/01-overview.png" width="600" alt="Overview page of the Calgary building permits Power BI report: KPI cards, monthly permit trend and top communities"></a>

### 🍽️ [Calgary Restaurants: A Multi-Source Data Study](https://github.com/iizzaa/calgary-restaurants-multisource) (team of four)
How do cuisine, price and dietary options vary across Calgary's neighbourhoods, and how do they relate to income and transit? We linked 2,639 restaurants to 313 communities using five acquisition methods: OpenStreetMap and census APIs, geospatial joins, web scraping, PDF extraction and OCR of menu images. Key finding: restaurant density falls as neighbourhood income rises (ρ = −0.45) and follows transit.
**My part:** the OCR pipeline for image-only menus (Tesseract + OpenCV, 98% dish recall on a synthetic test suite) and integration of all four sources into one validated dataset with coverage reports and a data dictionary.
`Python` `pandas` `GeoPandas` `Web scraping` `OCR` `OpenCV` `APIs` `Data integration`

<a href="https://github.com/iizzaa/calgary-restaurants-multisource"><img src="https://raw.githubusercontent.com/iizzaa/calgary-restaurants-multisource/main/Person_A/figures/fig1_restaurants_per_1000.png" width="450" alt="Choropleth map of restaurants per 1,000 residents across Calgary communities"></a>

### 🌍 [Who Is Responsible for Global CO₂ Emissions?](https://github.com/iizzaa/co2-responsibility-analysis)
A data visualization study of 275 years of emissions data. It shows that the "biggest polluter" depends on how you measure: China leads today, the US leads in history, and India drops to last per person. It also finds that 20 of 24 wealthy countries cut CO₂ while their economies grew. The 9 charts are designed for general readers, with before-and-after redesigns.
`Python` `pandas` `matplotlib` `Jupyter` `Data storytelling`

<a href="https://github.com/iizzaa/co2-responsibility-analysis"><img src="https://raw.githubusercontent.com/iizzaa/co2-responsibility-analysis/main/figures/fig3_rank_slope.png" width="600" alt="Slope chart showing how country CO₂ rankings change by measure"></a>

### 💳 [Credit Card Default Analysis](https://github.com/iizzaa/credit-card-default-analysis)
An analysis of 30,000 credit card clients that looks at which repayment patterns go with default. It's built as a modular Python pipeline: data loading and quality checks, cleaning and feature engineering, statistical summaries, and 9 charts. The strongest signal: clients with no late months defaulted 11.7% of the time, compared with 70.3% for clients who were late in all six months.
`Python` `pandas` `NumPy` `matplotlib` `Data cleaning` `EDA`

<a href="https://github.com/iizzaa/credit-card-default-analysis"><img src="https://raw.githubusercontent.com/iizzaa/credit-card-default-analysis/main/fig7_default_vs_delays.png" width="500" alt="Bar chart: default rate rises with the number of months with a payment delay"></a>

### 🎵 [Mood-to-Music](https://github.com/ssaniaaa/mood-to-music) (hackathon project)
A web app that reads how you're feeling from your text or voice and recommends Spotify playlists to match, in six languages. Built by a team of four.
**My part:** the sign-up and sign-in flow (form validation, password rules, session handling, and redirecting users once they're signed in).
`Python` `Flask` `JavaScript` `HTML/CSS` `Spotify Web API` `Firebase Auth`

---

## 🧰 Tools I use

**Languages:** Python · SQL (MySQL) · DAX · JavaScript · HTML/CSS
**Data & BI:** Power BI · Power Query · Excel · pandas · NumPy · GeoPandas · matplotlib · Jupyter
**Data acquisition:** REST APIs · Web scraping (BeautifulSoup, Playwright) · PDF extraction (pdfplumber) · OCR (Tesseract, OpenCV)
**Web:** Flask
**Tools:** Git & GitHub · VS Code

<!--
Optional: GitHub stats card. Uncomment to show it.
![Izza's GitHub stats](https://github-readme-stats.vercel.app/api?username=iizzaa&show_icons=true&hide_border=true)
-->
