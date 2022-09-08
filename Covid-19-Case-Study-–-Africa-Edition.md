# Covid-19 Case Study – Africa Edition

## Brief Introduction:
Coronavirus disease 2019 (COVID-19) is defined as illness caused by a novel coronavirus called severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2; formerly called 2019-nCoV), which was first identified amid an outbreak of respiratory illness cases in Wuhan City, Hubei Province, China.
In this case study, I focused on telling the Covid-19 African story with regards to whether or not Africa handled the outbreak efficiently.

## Problem Statement:
The dataset comprises of the different data that was collated from all the countries in the world with regards to Covid-19. 
The aim of this case study is to identify the countries that handled the pandemic efficiently and the countries that didn’t. That way we are able to identify the countries that lacked the necessary resources to combat the pandemic.

## Phase 1: Ask
Here, we asked the following questions:
* What is the total number of deaths in Africa that was caused by the Covid-19 pandemic?
* How many countries were affected?
* How many countries got the booster shots?
* What is the ratio of countries that have gotten both vaccination shots and booster shots to the countries that have not administered booster shots?
* What countries had the highest death percentage?
* What countries had the highest Covid-19 cases?
* What is the rate of people vaccinated to the fatality rate in African countries?
* What are the top 5 got the booster shots?
* What countries had the highest new cases?
* What countries had the highest and lowest amount of deaths in Africa?

## Phase 2: Prepare
The dataset used to provide the insights for this case study was gotten from Our World in Data. It is a vast dataset that spans from the inception of the Covid-19 pandemic in late 2019 up until present day, 2022. In this phase, the necessary dataset that will be used will be researched upon, sourced, and provided for the analysis.

**Guiding Questions:**

**1. Where is the dataset located?**
The dataset is located on Our World in Data.

**2. How is the dataset arranged and organized?**
The dataset used for this analysis upon the initial uncleaned form, comes in a csv format with thousands of rows.

**3. Are there issues with bias or credibility in this data? Does your data ROCCC?**
No, there is no issue with bias or credibility of this data. It was gotten directly from the source.

**4. How are you addressing licensing, privacy, security, and accessibility?**
For the licensing, the dataset was made public directly by Our World in Data, which therefore means that it is open to the public to use for the analysis.

**5. How did you verify the data’s integrity?**
For this dataset, I ensured to check the dataset for accuracy, completeness, consistency, and trustworthiness of the data throughout its lifecycle and by doing this, it shows that the dataset has consistent columns, and each column has the essential type of data required.

**6. Are there any problems with the data?**
Personally, I would have preferred that the dataset had more insightful data that could be used to aid the analysis.

## Phase 3: Process
This phase will prepare the dataset for analysis and ensure that data has been compiled, filtered, sorted, and cleaned appropriately.

**Guiding Question:**

**What tools were used for the analysis?**

* Microsoft SQL Server Management Studio
* VSCode 
* Microsoft Power BI

**Cleaning Activities:**

1. Download the dataset from Our World in Data platform.
2. Import the different datasets into the Microsoft SQL Server Management Studio.
3. Clean the dataset in the Microsoft SQL Server Management Studio by filtering for the particular location that is to be analysed.
4. Perform a sense check to ensure that the dataset has all the necessary info required for the analysis.

## Phase 4: Analyze
I was able to completely comprehend the different data in the "cleaned dataset" at this step and see how I can get insights that would be essential and beneficial to a successful study.

I was able to find relevant data in the dataset to support my analysis.

These are the numerous inferences I could make from the data.
* Number of Deaths
* Countries Affected by the Covid-19 Pandemic
* Booster Shot Countries
* Countries with the highest ICU Patients
* Death and Population Stats
* Highest New Cases
* Top 5 Countries with High Booster Shots
* People Vaccinated by Fatality Percentage
* Highest Covid-19 Cases
* Highest Death Percentage
* Top 10 Highest Booster Shots vs Vaccinated Shots

**Analysis Insights:**
**Number of Deaths:** For this insight, I was able to get the total number of individuals who had died in Africa as a result of the pandemic.

```SQL
SELECT SUM(CONVERT(int, new_deaths)) AS total_number_of_deaths
FROM CovidDeaths
WHERE continent = 'Africa' and new_deaths IS NOT NULL
GROUP BY continent
```

**Countries Affected by the Covid-19 Pandemic:** Here, I was able to get the total number of countries that were affected by Covid-19.

```SQL
SELECT COUNT(DISTINCT location) AS number_of_countries_affected
FROM CovidDeaths
WHERE continent = 'Africa'
```

**Booster Shot Countries:** Here, I was able to get the different countries that got the booster shot.

```SQL
SELECT COUNT(DISTINCT location) AS gotten_booster_shots
FROM CovidVaccinations
WHERE continent = 'Africa' and total_boosters != 0
```

**Countries with the highest ICU Patients:** Here, I was able to get the countries with the highest number of ICU Patients.

```SQL
SELECT location, COUNT(CONVERT(int, icu_patients)) AS total_icu_patients, population
FROM CovidDeaths
WHERE continent = 'Africa' and icu_patients IS NOT NULL
GROUP BY location, population
ORDER BY population DESC
```

**Death and Population Stats:** Here, I was able to get the top 10 countries with the highest death rate in relation to their population rate.

```SQL
SELECT DISTINCT  location, population, SUM(CAST(new_cases AS float)) AS total_cases, SUM(CONVERT(float,new_deaths)) AS total_deaths, (SUM(CONVERT(float,new_deaths))/SUM(CAST(new_cases AS float)))*100 AS death_percentage
FROM CovidDeaths
WHERE continent = 'Africa' and new_cases IS NOT NULL and new_deaths IS NOT NULL
GROUP BY location, population
ORDER BY death_percentage DESC
```

**Highest New Cases:** Here, I was able to get the top 5 highest new cases.

```SQL
SELECT TOP 10 location, date, new_cases
FROM CovidDeaths
WHERE continent = 'Africa'
GROUP BY location, date, new_cases
ORDER BY 3 DESC
```

**Top 5 Countries with High Booster Shots:** Here, I was able to get the top 5 countries with High Booster Shots.

```SQL
SELECT location, COUNT(DISTINCT total_boosters) AS booster_shot
FROM CovidVaccinations
WHERE continent = 'Africa' and total_boosters != 0
GROUP BY location
ORDER BY booster_shot DESC
```

**People Vaccinated vs Fatality Percentage:** Here, I was able to get the number of people vaccinated and also the fatality rate of the Top 10 most vaccinated countries.

```SQL
SELECT location, SUM(CAST(new_deaths as int)) AS highest_death_count, population, (SUM(CAST(new_deaths as int))/population)*100 AS fatality_percentage
FROM CovidDeaths
WHERE continent = 'Africa' and new_deaths IS NOT NULL
GROUP BY location, population
ORDER BY fatality_percentage DESC
```

**Highest Covid-19 Cases:** Here, I was able to get the countries with the highest number of Covid-19 cases.

```SQL
SELECT TOP 10 location, date, new_cases
FROM CovidDeaths
WHERE continent = 'Africa'
GROUP BY location, date, new_cases
ORDER BY 3 DESC
```

**Highest Death Percentage:** Here, I was able to get the countries with the highest death percentage.

```SQL
SELECT DISTINCT  location, population, SUM(CAST(new_cases AS float)) AS total_cases, SUM(CONVERT(float,new_deaths)) AS total_deaths, (SUM(CONVERT(float,new_deaths))/SUM(CAST(new_cases AS float)))*100 AS death_percentage
FROM CovidDeaths
WHERE continent = 'Africa' and new_cases IS NOT NULL and new_deaths IS NOT NULL
GROUP BY location, population
ORDER BY death_percentage DESC
```

**Top 10 Highest Booster Shots vs Vaccinated Shots:** Here, I was able to get the Top 10 countries with the highest booster shots and vaccinated shots.

```SQL
SELECT location, population, MAX(new_cases) AS highest_infection_count, MAX(new_cases/population)*100 AS population_percentage
FROM CovidDeaths
WHERE continent = 'Africa'
GROUP BY location, population                                                                                                                                                                                                                                                  
ORDER BY 4 desc
```

## Phase 5: Share (Complete Report)
![Covid-19 Report - Africa](https://github.com/donaldebube/Covid19-Report-Africa/blob/master/wiki_images/Covid%20Case%20Study.png)

**Link to Report:** [Covid-19 Report - Africa Edition](https://app.powerbi.com/view?r=eyJrIjoiODEyNjZhMjQtMmRjOC00M2ZhLWE1YWEtMDBjN2VlMTM0ODI4IiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9&pageName=ReportSectionfb3b92e464b6bd717c6f)

## Phase 6: Act 
**Findings of the Analysis**
The data shows the following based on my examination for the Covid-19 dataset from 2019 up until present day:
* Population and Deaths diverged the most when the location was Ethiopia, when the Population was 120,275,455 higher than Deaths.
* South Africa and Tunisia had the highest number of people that died from Covid-19.
* At 120283026, Ethiopia had the highest Population and was 1,685.87% higher than Libya, which had the lowest Population at 6735277.
* Country with the highest ICU Patients for South Africa (873) was higher than Algeria (696).
* South Africa accounted for 55.64% of Country with the highest ICU Patients.
* Zimbabwe accounted for 17.94% of People Vaccinated.
* 209.43% higher than Namibia, which had the lowest People Vaccinated at 138528.
* People Vaccinated and Fatality Percentage diverged the most when the location was Zimbabwe, when People Vaccinated were 428652 higher than Fatality Percentage.
* South Africa accounted for 63.96% of total covid-19 cases.
* Sudan accounted for 28.01% of Death Percentage.
* Zimbabwe accounted for 27.01% of total booster.
* Total vaccinated and Total booster diverged the most when the location was Zimbabwe, when total vaccinated were 284 higher than total booster.

## Recommendations:
The key points to take note of with regards to the Covid-19 pandemic is that:
* People in Africa should be properly sensitized about the benefits of taking the Covid-19 vaccines. Africa is a continent with the highest level of illiteracy, this makes it harder for majority of people in Africa to fully comprehend the Covid-19 pandemic.

* More vaccines and health care workers from the W.H.O should be mobilised into different African countries, so as to ensure that vaccines are properly administered to African citizens without bias.

* African countries should be well equipped with state of the art medical tools and machines that can aid manage the  Covid-19 pandemic. 




