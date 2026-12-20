# Hi, I’m Ruihan Zhang 👋

I’m pursuing an M.S. in Computer Science at NYU and graduating in **May 2027**. I’m looking for a **full-time software engineering internship in Spring 2027** or a **2027 new grad SWE role**.

[Portfolio](https://teachmecodepleaz.github.io/) · [LinkedIn](https://www.linkedin.com/in/ruihan-z-53b78b395)

## Experience

**Software Engineering Intern · CIeNET Technologies** &nbsp; · &nbsp; Jul 2024 – Jan 2025

Developed Python tools for C-ATS Auto, an automotive test automation platform, and verified their behavior on test devices using Android Debug Bridge (ADB).

## Tech stack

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
- **Web and storage** · Django REST Framework, JDBC, Jackson, SQLite, H2
- **Data and ML** · PySpark, Spark SQL, Parquet, Gemini API, Hadoop MapReduce, XGBoost, Unsloth, NumPy, OpenCV
- **Testing and builds** · JUnit, Mockito, MockMvc, Maven, Jenkins
- **Development** · Git, Gerrit, Jira, Linux, ADB

</details>

## Full-stack applications

### [JobTrack Pro](https://github.com/TeachMeCodePleaz/JobTrack-Pro)

`Java` `Spring Boot` `JavaScript` `JDBC` `SQLite` · Independent project

A single dashboard for tracking applications, exploring openings and comparing a résumé with a job description.

- **Listing refresh** · Three workers fetch GitHub branches concurrently with `CompletableFuture`. The parser keeps up to 50 distinct company and role pairs.
- **Storage** · A dedicated executor serializes SQLite writes through parameterized JDBC statements.
- **Résumé workshop** · Gemini 2.5 Flash compares a résumé with a job description. Jackson parses the JSON response so the UI can show skill gaps.

[Source](https://github.com/TeachMeCodePleaz/JobTrack-Pro) · [Scheduled fetcher](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/service/GitHubApiMonitor.java) · [Write queue](https://github.com/TeachMeCodePleaz/JobTrack-Pro/blob/main/src/main/java/com/jobtrack/db/DatabaseExecutor.java)

<img src="jobs.jpg" width="760" alt="JobTrack Pro application editor and dashboard with sample interview, assessment and offer statuses">

<details>
<summary>Market dashboard · 50 sample openings</summary>

<img src="market.jpg" width="760" alt="Sample openings by employer and latest job listings">

</details>

### [Textbook Genius](https://github.com/OkenBarrel/TestbookGenius)

`React` `Python` `Django REST Framework` · Team project

A six-person project for finding textbooks and discussing them in the context of a specific course and instructor.

I implemented email verification and atomic account creation, so a failed profile insert also rolls back the user record. I also built the React discussion component and Django ORM queries that keep comments tied to each course and instructor. Profile updates accept multipart avatar uploads without requiring students to resubmit every field.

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

A Spark pipeline processed **169 million NOAA station-days** from 2000 through 2025. I built annual and seasonal aggregations using valid observation days for each hazard, then used Spark SQL window functions to rank states. Raising the minimum coverage from 180 to 270 or 330 valid days changed the rates but preserved the ranking for each hazard.

[![Annual exposure to extreme heat, severe cold and heavy precipitation in Texas, Iowa and Wisconsin, 2000–2025](https://raw.githubusercontent.com/TeachMeCodePleaz/livestock-weather-risk/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)

[Source](https://github.com/TeachMeCodePleaz/livestock-weather-risk) · [Exposure calculations](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics.py) · [Extended analysis](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/src/livestock_weather/analytics_extended.py) · [Run the pipeline](https://github.com/TeachMeCodePleaz/livestock-weather-risk/blob/main/scripts/run_weather_analytics.py)

### Network Traffic Triage

[Evaluation and pipeline](https://teachmecodepleaz.github.io/#network-traffic)

`Python` `Unsloth` `LoRA` `XGBoost` · Independent project

- **Language model** · Fine-tuned LFM2.5-350M to label UNSW-NB15 traffic. All 858 responses on a stratified sample reused for model selection parsed as JSON. Binary macro F1 was **0.8352**, while multiclass macro F1 was **0.5433**.
- **Two-stage XGBoost classifier** · Policy checks route permitted traffic to a binary detector. Only flagged flows reach an eight-class model. On **297,614 held-out flows** separated by feature fingerprint, the detector achieved **93.50% attack recall** and **90.03% attack F1**.

<details>
<summary>Detection and classification results for 9,151 held-out attacks</summary>

<img src="triage.png" width="710" alt="7,979 correctly categorized attacks, 577 detected but misclassified and 595 missed">

</details>

### Missing Data and Fairness in Clinical Prediction

[Study results](https://teachmecodepleaz.github.io/#missing-data)

`SUPPORT2` `Imputation` `Model evaluation` · Team project

I simulated missing lab measurements in a study of **8,832 patients**. A fairness penalty narrowed the racial error gap in 14 of 32 scenarios, but estimates worsened for both groups in all 14. The gap in true positive rates for mortality prediction narrowed in only 1 of 58 comparisons.

<details>
<summary>How the penalty affected estimation errors</summary>

<img src="imputation.png" width="710" alt="Estimation error gaps by sex and race at different penalty weights">

</details>

## Computer vision and embedded systems

**[Digital Image Watermarking](https://teachmecodepleaz.github.io/#watermarking)** · Python, OpenCV, NumPy  
Feature matching and RANSAC alignment raised watermark recovery from **42% to 97%** under a simulated 15° rotation in my undergraduate thesis. [View the extraction interface](https://teachmecodepleaz.github.io/w13.png)

**[Child Companion Crawling Robot](https://teachmecodepleaz.github.io/#robot)** · C, Verilog, UART  
I implemented sensor-driven control for six movement patterns and a state machine for UART commands and status updates. The team integrated infrared control and MP3 playback for music and classical Chinese poetry. [Watch the gait demo](https://teachmecodepleaz.github.io/robot-sound.mp4?v=gait)
