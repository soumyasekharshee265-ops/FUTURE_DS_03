# 📊 Analysis of College Event Feedback Using Data Analytics


### 📌 Project Overview

Higher education institutions conduct multiple academic, technical, and cultural events to improve student engagement and development. After each event, student feedback is collected to evaluate effectiveness and satisfaction.

This project focuses on analyzing college event feedback data (CSV format) using Python Data Analytics + Natural Language Processing (NLP) to extract meaningful insights, understand satisfaction patterns, and highlight areas for improvement.


### 🎯 Business Problem Statement

Colleges and universities collect a large volume of student feedback, but it is often limited to basic numerical summaries. Manual analysis is time-consuming and fails to capture deeper insights such as sentiment and recurring concerns.

Without applying advanced analytics and NLP, valuable information about student expectations and dissatisfaction can remain hidden.


### ✅ Objective

The main objective of this project is to transform structured and semi-structured student feedback into actionable insights by:

Cleaning and preparing survey feedback data

Evaluating satisfaction trends across departments/courses

Identifying strongest and weakest feedback areas

Performing sentiment analysis using NLP techniques

Supporting data-driven decision making for event improvement


### 🛠 Tools & Libraries Used

Tool / Library			Purpose
Google Colab			Online coding environment
Pandas				Data loading & manipulation
Seaborn / Matplotlib		Data visualization
TextBlob			Sentiment analysis (NLP)


### 📂 Dataset

Feedback dataset collected via online surveys

Stored in CSV format

Includes course-wise event feedback and multiple rating weightage columns


### 🔍 Project Workflow

1️⃣ *Data Cleaning & Loading*

Imported dataset into Python using Pandas

Calculated rating percentage using:

   Total Feedback Given

Total Configuration

Verified and explored the dataset structure

2️⃣ *Rating Analysis*

Aggregated ratings question-wise

Identified:

Top strengths

Top improvement areas

3️⃣ *Natural Language Processing (Sentiment Analysis)*

Applied TextBlob polarity-based sentiment analysis

Sentiment distribution summary:

Neutral: 48

Positive: 2

Negative: 0

4️⃣ *Data Visualization*

Average satisfaction rating by department

Distribution of student ratings (histogram)


### 📈 Key Insights

⭐ Highest Satisfaction Courses

B.Tech (CSE) showed strong performance and high satisfaction

MBA and MCA also ranked high due to effective alignment with student expectations

M.Tech programs maintained stable satisfaction levels


### 💪 Strongest Feedback Areas

Professional Value received the highest ratings

Content Depth performed strongly

Interaction Level was rated positively


### ⚠ Areas Needing Improvement

Some dimensions scored comparatively lower:

Overall learning outcome

Content quality consistency

Speaker interaction


### 🧠 Sentiment Findings

Most feedback remained neutral

Very few extreme positive/negative responses were observed

Suggests feedback is mostly rating-based and needs open-ended comments for richer insights


### ✅ Recommendations

To improve future college events:

Increase interactivity (workshops, discussions, live demos, Q&A)

Enhance speaker effectiveness and student engagement

Focus on measurable learning outcomes

Add qualitative feedback fields (open-ended comments)

Perform continuous feedback monitoring for improvement


### 📌 Conclusion

The analysis shows that college events are generally well-received, especially in terms of professional value and content depth. However, improvements in interaction, delivery style, and learning assessment can significantly enhance student satisfaction.

This project provides a structured and data-driven approach to help institutions plan better events and improve overall student experience.
