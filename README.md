# Ruihan Zhang

**Software Engineer · Backend & Data Engineering**  
M.S. in Computer Science at NYU Tandon · May 2027 · New York, NY  
Open to 2027 new grad roles · [Portfolio](https://teachmecodepleaz.github.io/) · [LinkedIn](https://www.linkedin.com/in/ruihan-z-53b78b395)

I build backend services in **Java** and data pipelines with **Python and Spark**. During my internship at **CIeNET Technologies**, I built automotive test tools and traced false alarms in display checks to a screen-boundary edge case.

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-244663?style=flat&amp;logo=openjdk&amp;logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-367645?style=flat&amp;logo=springboot&amp;logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-326895?style=flat&amp;logo=python&amp;logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-355367?style=flat&amp;logo=sqlite&amp;logoColor=white">
  <img alt="Apache Spark" src="https://img.shields.io/badge/Apache%20Spark-B84922?style=flat&amp;logo=apachespark&amp;logoColor=white">
  <img alt="Django" src="https://img.shields.io/badge/Django-165440?style=flat&amp;logo=django&amp;logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-343740?style=flat&amp;logo=javascript&amp;logoColor=F7DF1E">
  <img alt="React" src="https://img.shields.io/badge/React-163954?style=flat&amp;logo=react&amp;logoColor=61DAFB">
</p>

<details>
<summary>Additional languages and tools</summary>

- **Languages** — C, C++, HTML, CSS
- **Backend and data** — Django REST Framework, JDBC, SQLite, PySpark, Hadoop MapReduce
- **Testing and development** — JUnit, Mockito, Git, Gerrit, Jenkins, Maven, Linux
- **Machine learning and vision** — XGBoost, NumPy, OpenCV

</details>

## Full-stack applications

### [JobTrack Pro](https://github.com/TeachMeCodePleaz/JobTrack-Pro)

`Java` `Spring Boot` `JavaScript` `JDBC` `SQLite` · Independent project

I built a JavaScript dashboard backed by Spring Boot REST APIs. Users can track applications, explore openings, and compare a résumé with a job description.

- **Fetching listings** — Every 30 seconds, a scheduled task uses `CompletableFuture` and a three-thread pool to request GitHub branches in parallel.
- **Saving changes** — A dedicated single-thread executor queues SQLite writes so they run one at a time.

<img src="https://raw.githubusercontent.com/TeachMeCodePleaz/TeachMeCodePleaz/main/jobtrack.png" width="710" alt="JobTrack Pro demo showing 50 openings, top hiring companies and role listings">

[Source](https://github.com/TeachMeCodePleaz/JobTrack-Pro) · [Scheduled fetcher](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/service/GitHubApiMonitor.java) · [Write queue](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/db/DatabaseExecutor.java)

### [Textbook Genius](https://github.com/OkenBarrel/TestbookGenius)

`React` `Python` `Django REST Framework` · Team project

Our six-person team built a platform for finding textbooks by course and instructor. I worked across the React frontend and Django backend on registration, profiles, and discussions.

- **Accounts** — I implemented email verification and created the user and profile in one transaction so a failed profile insert rolls back both writes.
- **Discussions** — I linked comments to a textbook’s use in a specific class, keeping conversations separate when different instructors assign the same book.

[Team repository](https://github.com/OkenBarrel/TestbookGenius) · [React discussion UI](https://github.com/OkenBarrel/TestbookGenius/blob/main/textbook_genius/reactapp/src/components/CommentComponent.js) · [Django API](https://github.com/OkenBarrel/TestbookGenius/blob/main/textbook_genius/api/views.py)

<img src="https://raw.githubusercontent.com/TeachMeCodePleaz/TeachMeCodePleaz/main/textbook.png" width="550" alt="Original Chinese-language search interface wireframe with grade filters and textbook results">

*Team design mockup · Students can search by textbook, course, or instructor.*

## Data engineering and machine learning

### [U.S. Weather Exposure for Livestock Planning](https://github.com/TeachMeCodePleaz/livestock-weather-risk)

`PySpark` `Spark SQL` `Parquet` · Team project

Our team processed **169 million NOAA station-day records** from 2000–2025 to compare potential livestock locations. I implemented annual and seasonal exposure rates, trend estimates, and sensitivity checks for extreme heat, severe cold, and heavy rain.

I calculated each station’s rate using only valid observation days, then averaged eligible stations within each state and year. That gives each station equal weight even when reporting frequency varies. I tested how the results changed when the minimum coverage rose from **180 to 270 or 330 days** per year.

[![Annual exposure to extreme heat, severe cold and heavy precipitation in Texas, Iowa and Wisconsin, 2000–2025](https://raw.githubusercontent.com/TeachMeCodePleaz/livestock-weather-risk/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)

[Source](https://github.com/TeachMeCodePleaz/livestock-weather-risk) · [Exposure calculations](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics.py) · [Extended analysis](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics_extended.py) · [Run the pipeline](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/scripts/run_weather_analytics.py)

### Network Traffic Triage

`Python` `XGBoost` `UNSW-NB15` · Independent project

I built a pipeline that checks policy rules first, then uses one classifier to flag suspicious traffic and a second to identify the attack category. I split records by feature fingerprint to keep duplicate flows out of the evaluation.

On **297,614 held-out flows**, the detector achieved **93.50% attack recall** and **90.03% attack F1**. Across all 9,151 attack flows, the pipeline detected and correctly categorized **87.19%**.

<img src="https://raw.githubusercontent.com/TeachMeCodePleaz/TeachMeCodePleaz/main/triage.png" width="710" alt="Of 9,151 attacks, 7,979 were categorized correctly, 577 were detected but misclassified and 595 were missed.">

### Missing Data and Fairness in Clinical Prediction

`SUPPORT2` `Imputation` `Model Evaluation` · Team project

Does a smaller gap in lab estimation errors lead to fairer mortality predictions? In a study of **8,832 patients**, I masked known lab values to simulate missing data and compared estimates with the original measurements across demographic groups.

Our team found that a fairness penalty narrowed the racial gap in estimation error in **14 of 32 scenarios**. In all 14, both groups’ errors increased. Tracking each group’s error alongside the gap made that trade-off visible.

<img src="https://raw.githubusercontent.com/TeachMeCodePleaz/TeachMeCodePleaz/main/imputation.png" width="710" alt="Imputation error gaps by penalty weight for sex and race across four missingness patterns">

*Team results · A stronger penalty generally reduced the gap by race, while the gap by sex changed little.*

<details>
<summary><strong>Digital Image Watermarking</strong> · Python · OpenCV · Independent project</summary>

I used feature matching and RANSAC to realign rotated images before extracting a watermark. Under a simulated 15° rotation, extraction success rose from **42% to 97%** compared with extraction without feature alignment.

</details>
