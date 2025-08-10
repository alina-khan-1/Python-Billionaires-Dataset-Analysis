# Billionaires Dataset Analysis
### Overview
This project is an Exploratory Data Analysis (EDA) of the global billionaires dataset.
The main goal is to explore patterns of wealth distribution, industries, countries, demographics, and their relationship with economic indicators such as GDP, CPI, and education. The analysis provides meaningful insights into where wealth is concentrated, how it is created, and the economic contexts in which billionaires thrive.

### Project Workflow
#### 1. Data Cleaning & Preprocessing
- Removed duplicates and handled missing values in key columns (organization, title, residenceStateRegion, state, cpi_country, cpi_change_country, tax_revenue_country_country, life_expectancy_country, gross_tertiary_education_enrollment, total_tax_rate_country, gross_primary_education_enrollment_country, gdp_country, latitude_country, longitude_country, population_country, birthYear, birthDay, birthMonth, birthDate, city, age, country, firstName)
- Converted numeric fields (finalWorth, gdp_country, cpi_country, birthYear, birthDay, birthMonth, birthDate, age) to proper data types for analysis.
- Standardized categorical values (industry, country names).

#### 2. Exploratory Data Analysis (EDA)**
- **Descriptive Statistics**
- Total Billionaires: 2370
- Average Net Worth: 4.78 billion
- Highest Net Worth: 2.11 billion (Bernard Arnault & family, France, Fashion & Retail)
- Youngest Billionaire: Clemente Del Vecchio, 18 (Inherit)
- Oldest Billionaire: David Murdock, 99 B (Self-made)

- **Top Industries by Average Net Worth**
- Automotive – $7.67B
- Logistics – $6.93B
- Telecom – $6.79B

- **Country & City Distribution**
- Countries with Most Billionaires: USA, China, India, Germany, Russia.
- Cities with Most Billionaires: New York (98), Beijing (66), Moscow (60), London (59), Shanghai (58).

- **Self-Made vs Inherited Wealth**
- 70% self-made vs 30% inherited breakdown.

#### 3. Correlation Analysis
**GDP vs Billionaire Count**
- Strong positive correlation (0.97) → Wealth concentration is heavily tied to GDP size.
**CPI (Cost of Living Index) Relationships**
- CPI vs CPI Change: Moderate positive correlation (0.43) → Countries with high CPI tend to have gradual price changes.
- CPI vs Life Expectancy: Strong negative correlation (-0.75) → Higher cost-of-living countries tend to have slightly lower life expectancy.
- CPI vs Gross Tertiary Education Enrollment: Negative correlation (-0.46) → Countries with lower living costs tend to have higher university enrollment rates.

#### 4. Age Demographics
- Majority are Matured (50–70 years): 1,526
- Old Adults (70+): 543
- Middle Age (35–50): 277
- Young (<35): Only 23

### Key Insights
#### 1. Industry Trends
- Automotive and Logistics industries have the highest average net worth per billionaire.
- Technology ranks high in billionaire creation, but with slightly lower average net worth than heavy industries.

#### 2. Geographic Patterns
- USA is the largest hub, both in total and per-city concentration.
- Asian cities like Beijing, Shanghai, Mumbai, and Shenzhen are rapidly catching up.

#### 3. Wealth Creation Pathways
- Technology, Finance, and Retail industries show high proportions of self-made billionaires.
- Real Estate, Mining, and Manufacturing often have wealth through inheritance or long-standing family businesses.

#### 4. Economic Relationships
- GDP is a strong predictor of billionaire count, but not the only factor — countries with smaller GDPs can still have high billionaire density if certain industries dominate.

### Business & Policy Implications
- Countries aiming to boost billionaire creation should invest in innovation-driven industries (e.g., tech, finance).
- Lower living costs can indirectly support higher education access, potentially leading to entrepreneurial success.
- Urban hubs with strong infrastructure, financial markets, and global connectivity attract billionaire wealth.

### Tools & Libraries
- Python – Data analysis & cleaning
- Pandas, NumPy – Data wrangling
- Matplotlib, Seaborn – Data visualization
- Jupyter Notebook – Analysis environment

### Visualization Techniques Used
- Bar Charts (Industry, Country, City distributions)
- Scatter Plots (GDP vs Billionaire Count, CPI relationships)
- Pie Charts (Self-made vs Inherited, Gender)
- Correlation Heatmaps
- Age Distribution Charts

### Dataset Source
- <a href = "https://www.kaggle.com/datasets/nelgiriyewithana/billionaires-statistics-dataset/data">Billionaires Statistics Dataset (2023).</a>
