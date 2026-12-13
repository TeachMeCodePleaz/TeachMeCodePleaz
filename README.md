# Ruihan Zhang

**Software Engineer · Backend & Data Engineering**  
M.S. in Computer Science at NYU Tandon · May 2027 · New York, NY  
Open to 2027 new grad roles · [rz3373@nyu.edu](mailto:rz3373@nyu.edu)

I build backend services in **Java** and data pipelines with **Python and Spark**. My recent work ranges from deciding which operations can run in parallel in a [job tracker](https://github.com/TeachMeCodePleaz/JobTrack-Pro) to comparing [169 million weather observations](https://github.com/TeachMeCodePleaz/livestock-weather-risk) without giving extra weight to stations that report more often.

Previously, I interned at **CIeNET Technologies**, where I built Python tools for automotive testing and traced false alarms in display checks to a screen-boundary edge case.

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-244663?style=flat&amp;logo=openjdk&amp;logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-367645?style=flat&amp;logo=springboot&amp;logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-326895?style=flat&amp;logo=python&amp;logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-355367?style=flat&amp;logo=sqlite&amp;logoColor=white">
  <img alt="Apache Spark" src="https://img.shields.io/badge/Apache%20Spark-B84922?style=flat&amp;logo=apachespark&amp;logoColor=white">
  <img alt="Django" src="https://img.shields.io/badge/Django-165440?style=flat&amp;logo=django&amp;logoColor=white">
</p>

## Selected projects

### [JobTrack Pro](https://github.com/TeachMeCodePleaz/JobTrack-Pro)

`Java` `Spring Boot` `JDBC` `SQLite` · Independent project

I built a web app to track job applications, explore openings, and compare a résumé with a job description. The backend handles two workloads with different concurrency needs.

- **Fetching listings** — Every 30 seconds, a scheduled task uses `CompletableFuture` and a three-thread pool to request GitHub branches in parallel.
- **Saving changes** — A dedicated single-thread executor queues SQLite writes so they run one at a time.

[Source](https://github.com/TeachMeCodePleaz/JobTrack-Pro) · [Scheduled fetcher](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/service/GitHubApiMonitor.java) · [Write queue](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/db/DatabaseExecutor.java)

### [U.S. Weather Exposure for Livestock Planning](https://github.com/TeachMeCodePleaz/livestock-weather-risk)

`PySpark` `Spark SQL` `Parquet` · NYU team project · Weather analytics

Our team processed **169 million NOAA station-day records** from 2000–2025 to compare potential livestock locations. I implemented annual and seasonal exposure rates, trend estimates, and sensitivity checks for extreme heat, severe cold, and heavy rain.

I calculated each station’s rate using only valid observation days, then averaged eligible stations within each state and year. That gives each station equal weight even when reporting frequency varies. I tested how the results changed when the minimum coverage rose from **180 to 270 or 330 days** per year.

[![Annual exposure to extreme heat, severe cold and heavy precipitation in Texas, Iowa and Wisconsin, 2000–2025](https://raw.githubusercontent.com/TeachMeCodePleaz/livestock-weather-risk/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)

[Source](https://github.com/TeachMeCodePleaz/livestock-weather-risk) · [Exposure calculations](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics.py) · [Extended analysis](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics_extended.py) · [Run the pipeline](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/scripts/run_weather_analytics.py)

### Network Traffic Triage

`Python` `Random Forest` `Logistic Regression` · NYU coursework

I checked **2.47 million** UNSW-NB15 network flows for duplicates and conflicting labels before splitting the data. I separated attack detection from eight-class categorization so I could tune the alert threshold independently.

On **9,151 validation attack flows**, the random forest scored **0.710 macro F1** compared with **0.474** for logistic regression. I used macro F1 to give rare attack categories the same weight as common ones.

## More work

<details>
<summary><strong>Missing data and fairness in clinical prediction</strong> · SUPPORT2 · Team research</summary>

I simulated missing lab values and compared estimation errors across demographic groups in a study of **8,832 patients**. Our team found that a fairness penalty narrowed the racial gap in imputation error in 14 of 32 scenarios. In all 14, both groups’ errors increased. Examining each group separately revealed what the gap alone concealed.

</details>

<details>
<summary><strong>Textbook Genius</strong> · Django REST Framework · React</summary>

On a six-person team, I implemented email verification, profile editing, avatar uploads, and discussion APIs. I wrapped account and profile creation in one atomic transaction so a failed profile insert would roll back the account too.

</details>

<details>
<summary><strong>Digital Image Watermarking</strong> · Python · OpenCV · Undergraduate thesis</summary>

I used feature matching and RANSAC to realign rotated images before extracting a watermark. Under a simulated 15° rotation, extraction success rose from **42% to 97%** compared with extraction without feature alignment.

</details>
