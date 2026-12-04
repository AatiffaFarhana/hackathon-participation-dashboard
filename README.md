# hackathon-participation-dashboard

An interactive Power BI dashboard for exploring student participation and performance across hackathons. The report presents college-wise participation trends and prize distribution, along with team-level wins, technology usage, and hackathon participation.

## 1. Project Overview

The **Student Hackathon Participation & Performance Dashboard** is a two-page Power BI report developed to analyze hackathon participation and performance. It helps explore participation across colleges, compare prize money across hackathons, identify yearly trends, and evaluate team-level achievements.

The dashboard presents these insights through interactive visualizations, summary cards, and filters.

## 2. Tech Stack

The dashboard was developed using the following tools and technologies:

- **Power BI Desktop** – Main platform used to create the dashboard and visualizations.
- **Microsoft Excel** – Used to prepare and manage the dataset.
- **Power Query** – Used for data import and preparation.
- **DAX (Data Analysis Expressions)** – Used to create calculated measures for participation, wins, prize money, and team performance.
- **File Format** – Power BI report (.pbix) for development and PNG images for dashboard previews.

## 3. Data Source

The dashboard uses a generated sample dataset containing approximately 1,000 hackathon participation records.

The dataset includes the following attributes:

- Student Name
- College Name
- Hackathon Name
- Year
- Team Name
- Project Title
- Technology Used
- Win/Loss Status
- Prize Money

The dataset was prepared for demonstration and dashboard development. Therefore, the visualized figures and insights represent sample-data results rather than verified real-world hackathon statistics.

## 4. Dashboard Features & Highlights

### Page 1: College-wise Performance

This page provides an overview of participation and performance across colleges and hackathons.

**Key Performance Indicators (KPIs)**

- **Highest Prize Money Won by a Team:** 20K
- **Top Performance Year:** 2020
- **Top College Participation:** BITS Pilani

**Visualizations**

- **Total Participations by College Name:** Compares participation counts across colleges and highlights colleges with higher participation.
- **Prize Money by Hackathon Name:** Compares the total prize money associated with different hackathons.
- **Win/Loss Status Distribution:** A pie chart showing the distribution of winning and losing participation records.
- **Total Participations by Year:** A line chart showing how participation changes across different years.

**Key Questions Answered**

- Which colleges have the highest participation?
- Which hackathons have the highest prize-money totals?
- How are wins and losses distributed?
- How does participation vary from year to year?

### Page 2: Team-wise Performance

This page focuses on team-level participation, wins, technologies, and prize totals.

**Interactive Filters and Summary**

- **Team Name Slicer:** Allows users to filter the report by selecting a particular team.
- **Top Performer Team:** Identifies the leading team based on total wins, using prize money won as a tie-breaker when teams have equal wins.
- **Team Summary:** Displays team names and their associated performance information.

**Visualizations**

- **Wins by Team:** A bar chart comparing the total wins recorded for each team.
- **Technologies Used by Teams:** A doughnut chart showing the distribution of technologies used, including IoT, AI, Big Data, Python, Cybersecurity, Machine Learning, TensorFlow, Deep Learning, and Blockchain.
- **Hackathons Attended by Teams:** A pie chart comparing hackathon participation across teams.
- **Team Performance Table:** Lists each team with its total wins and total prize money.

**Key Questions Answered**

- Which teams have recorded the highest number of wins?
- Which team has the highest prize money when wins are tied?
- What technologies are represented in team projects?
- How is hackathon participation distributed among teams?
- How do teams compare in total wins and prize money?

## 5. Insights & Use Cases

The dashboard helps explore the sample data from different perspectives:

- **College Comparison:** Identify colleges with higher participation in the dataset.
- **Yearly Trends:** Observe changes in participation across different years.
- **Hackathon Comparison:** Compare prize-money totals across hackathons.
- **Team Performance:** Identify leading teams based on wins and prize money.
- **Technology Trends:** Explore the technologies and technology combinations represented in team projects.

These insights can support academic analysis, hackathon reporting, and exploration of participation and performance patterns.

Since the dataset is generated, the findings are illustrative and should not be used as evidence of actual institutional or team performance.

## 6. Dashboard Screenshots

Screenshots of both dashboard pages are attached below for reference.

### College-wise Performance

![College-wise Performance Dashboard]([Screenshots of the Dashboard/College wise performance.png](https://github.com/AatiffaFarhana/hackathon-participation-dashboard/blob/main/Screenshots%20of%20the%20Dashboard/College%20wise%20performance.png)

### Team-wise Performance

![Team-wise Performance Dashboard](https://github.com/AatiffaFarhana/hackathon-participation-dashboard/blob/main/Screenshots%20of%20the%20Dashboard/Team%20wise%20performance.png)
