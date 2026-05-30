# Cyclistic-Bike-Share-Analysis_shreya
Google Data Analytics Capstone Project analyzing 12 months of rider data using Python and Tableau.
# 📊 Cyclistic Bike-Share Case Study: Case Study 1
**Course:** Google Data Analytics Capstone Project  
**Author:** Shreya G  

---

## 1. Introduction & Business Task
Cyclistic is a successful bike-share program featuring a fleet of over 5,800 bicycles and 692 tracking stations. The marketing team needs to design strategies aimed at converting casual riders into annual members. 

* **Business Objective:** Analyze historical trip data to understand how annual members and casual riders use Cyclistic bikes differently.
* **Stakeholders:** Lily Moreno (Director of Marketing), Cyclistic Executive Team.

---

## 2. Data Preparation & Processing
To understand rider behavior across an entire year, I analyzed 12 months of historical trip data (~5.6 million rows of data). 
* **Tool Used:** Python (Pandas library) via Jupyter Notebook.
* **Cleaning Actions:** Dropped duplicate entries, handled missing values, stripped whitespaces, formatted date/time stamps correctly, and extracted the day of the week for every trip.
* **Aggregation:** Grouped the clean dataset by rider type and day of the week to calculate total trip volumes for rapid visualization.

---

## 3. Data Visualization
Because exporting 5.6 million lines directly causes local hardware memory jams, I summarized the calculations down into a 14-row summary table in Python and exported it directly to **Tableau Public** for professional viz design.

### Weekly Ride Counts by User Type
![Cyclistic Bike Share Analysis Chart](cyclistic_chart.png)

---

## 4. Key Data Insights
* **Annual Members:** Display consistent, high ride volumes from Monday through Friday. Their usage significantly dips on weekends, strongly indicating that members rely on Cyclistic bikes primarily for daily professional and academic commuting.
* **Casual Riders:** Display lower usage during the week but their activity exponentially spikes on Fridays, Saturdays, and Sundays. This indicates casual riders utilize the service heavily for leisure, recreation, and weekend tourism.

---

## 5. Strategic Recommendations
Based on the visual patterns identified above, I recommend the following three strategies to maximize casual-to-member conversions:

1. **The "Weekend Warrior" Membership:** Launch a specialized, lower-tiered annual pass that grants unlimited access exclusively on Fridays, Saturdays, and Sundays to capture the massive recreational market segment.
2. **Geotargeted Seasonal Marketing:** Deploy digital and physical advertising at bike stations situated near major city parks, waterfronts, and tourist destinations specifically during weekend peak hours in the summer.
3. **In-App Milestones Promotions:** Implement a gamified notification system within the Cyclistic app. If a casual rider clocks more than three weekend trips in a single month, prompt them with a "Switch & Save" discount to convert to an annual membership instantly.
