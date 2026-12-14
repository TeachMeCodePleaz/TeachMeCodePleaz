# Ruihan Zhang

**Software Engineer** · M.S. in Computer Science at NYU Tandon · May 2027  
Open to **Spring 2027 full-time SWE internships** and **2027 new grad SWE roles**  
[Portfolio](https://teachmecodepleaz.github.io/) · [LinkedIn](https://www.linkedin.com/in/ruihan-z-53b78b395)

My projects range from full-stack web applications to large-scale data processing. At CIeNET Technologies, I developed Python tools for automotive testing and validated them on devices with Android Debug Bridge.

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
<summary>More languages and tools</summary>

- **Languages** · C, C++, HTML, CSS, Verilog
- **Web and storage** · Django REST Framework, JDBC, SQLite
- **Data and ML** · PySpark, Spark SQL, Hadoop MapReduce, XGBoost, Unsloth, NumPy, OpenCV
- **Testing and builds** · JUnit, Mockito, Maven, Jenkins
- **Development** · Git, Gerrit, Jira, Linux, ADB

</details>

## Full-stack applications

### [JobTrack Pro](https://github.com/TeachMeCodePleaz/JobTrack-Pro)

`Java` `Spring Boot` `JavaScript` `JDBC` `SQLite` · Independent project

A single dashboard for tracking applications, exploring openings and comparing a résumé with a job description. The Spring Boot backend fetches listings concurrently with a three-thread pool and `CompletableFuture`. A separate single-thread executor serializes writes to SQLite.

[Source](https://github.com/TeachMeCodePleaz/JobTrack-Pro) · [Scheduled fetcher](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/service/GitHubApiMonitor.java) · [Write queue](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/db/DatabaseExecutor.java)

<img src="jobs.jpg" width="760" alt="JobTrack Pro application editor and dashboard with sample interview, assessment and offer statuses">

<details>
<summary>Market dashboard · 50 sample openings</summary>

<img src="market.jpg" width="760" alt="Sample openings by employer and latest job listings">

</details>

### [Textbook Genius](https://github.com/OkenBarrel/TestbookGenius)

`React` `Python` `Django REST Framework` · Team project

A six-person project for finding textbooks and discussing them in the context of a specific course and instructor.

I implemented email verification, profile editing and course-specific discussions across React and Django REST Framework. Account creation uses a single database transaction so a failed profile insert rolls back the user record too.

[Team repository](https://github.com/OkenBarrel/TestbookGenius) · [React discussion UI](https://github.com/OkenBarrel/TestbookGenius/blob/main/textbook_genius/reactapp/src/components/CommentComponent.js) · [Django API](https://github.com/OkenBarrel/TestbookGenius/blob/main/textbook_genius/api/views.py)

<img src="register.jpg" width="47%" alt="Textbook Genius registration with email verification"> <img src="profile.jpg" width="47%" alt="Profile editor with a sample student profile and avatar upload">

<details>
<summary>Search and sign-in screens</summary>

<img src="search.jpg" width="47%" alt="Search by textbook, class or instructor"> <img src="login.jpg" width="47%" alt="Sign-in screen">

</details>

*Both apps are shown with sample data from read-only frontend demos.*

## Data engineering and machine learning

### [U.S. Weather Exposure for Livestock Planning](https://github.com/TeachMeCodePleaz/livestock-weather-risk)

`PySpark` `Spark SQL` `Parquet` · Team project

A Spark pipeline processed **169 million NOAA station-days** from 2000 through 2025. I built the annual and seasonal analyses and tested how missing observations affected state comparisons. Raising the minimum coverage from 180 to 270 or 330 valid days changed the rates but preserved the ranking for each hazard.

[![Annual exposure to extreme heat, severe cold and heavy precipitation in Texas, Iowa and Wisconsin, 2000–2025](https://raw.githubusercontent.com/TeachMeCodePleaz/livestock-weather-risk/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)

[Source](https://github.com/TeachMeCodePleaz/livestock-weather-risk) · [Exposure calculations](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics.py) · [Extended analysis](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics_extended.py) · [Run the pipeline](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/scripts/run_weather_analytics.py)

### Network Traffic Triage

`Python` `Unsloth` `LoRA` `XGBoost` · Independent project

- **Language model** · Fine-tuned LFM2.5-350M to label UNSW-NB15 traffic. All 858 responses on a stratified diagnostic sample parsed as JSON. Binary macro F1 was **0.8352**, while multiclass macro F1 was **0.5433**.
- **Two-stage classifier** · Policy checks route permitted traffic to a binary detector. Only flagged flows reach an eight-class model. On **297,614 held-out flows** separated by feature fingerprint, the detector achieved **93.50% attack recall** and **90.03% attack F1**.

<details>
<summary>Detection and classification results for 9,151 held-out attacks</summary>

<img src="triage.png" width="710" alt="7,979 correctly categorized attacks, 577 detected but misclassified and 595 missed">

</details>

### Missing Data and Fairness in Clinical Prediction

`SUPPORT2` `Imputation` `Model evaluation` · Team project

I simulated missing lab measurements in a study of **8,832 patients**. A fairness penalty narrowed the racial error gap in 14 of 32 scenarios, but estimates worsened for both groups in all 14. The gap in true positive rates for mortality prediction narrowed in only 1 of 58 comparisons.

<details>
<summary>How the penalty affected estimation errors</summary>

<img src="imputation.png" width="710" alt="Estimation error gaps by sex and race at different penalty weights">

</details>

## Computer vision and embedded systems

**Digital Image Watermarking** · Python, OpenCV, NumPy  
Feature matching and RANSAC alignment raised watermark recovery from **42% to 97%** under a simulated 15° rotation in my undergraduate thesis. [View the extraction interface](https://teachmecodepleaz.github.io/w13.png)

**Child Companion Crawling Robot** · C, Verilog, UART  
I implemented sensor-driven control for six movement patterns and a state machine for UART commands and status updates. The team integrated infrared control and MP3 playback for music and classical Chinese poetry. [Watch the gait demo](https://teachmecodepleaz.github.io/robot-sound.mp4?v=gait)
