  Global HIV Data Visualization and Geographical Mapping (2000–2024)

  Project Overview
This project explores **UNAIDS Global HIV Data (2000–2024)** through Python-based data visualization and geographical analysis.  
It aims to highlight **global progress**, **regional disparities**, and **treatment accessibility** using open-source data science tools.

The analysis combines **statistics**, **time-series visualization**, and **geographical mapping** to uncover how HIV prevalence, infections, and deaths have evolved over time.


 Objectives
- Analyze **trends** in HIV infections, AIDS-related deaths, and ART coverage (2000–2024).  
- Visualize **comparisons** between adult and child infection rates.  
- Examine the **relationship** between treatment access and mortality.  
- Map the **geographical distribution** of HIV across regions.  
- Demonstrate how **Python visualization tools** can transform global health data into insights.

 🧰 Technologies Used
| Library | Purpose |
|----------|----------|
| **Pandas** | Data cleaning and manipulation |
| **Matplotlib** | Static plots for time-series visualization |
| **Seaborn** | Trend, correlation, and comparison graphs |
| **Plotly** | Interactive world maps and dynamic charts |
| **GeoPandas** | Static geographical mapping |
| **Jupyter Notebook / Google Colab** | Execution environment |

---

## 📂 Dataset
**Source:** [UNAIDS Global HIV & AIDS Statistics, 2025](http://hivfinancial.unaids.org/hivfinancialdashboards.html)

Variables Included:
- People living with HIV (millions)  
- New HIV infections (millions)  
- AIDS-related deaths (millions)  
- Adults and children infection data  
- People on antiretroviral therapy (ART)  
- Global funding in USD billions  

Regional Data (2024):
- Eastern & Southern Africa  
- Western & Central Africa  
- Asia-Pacific  
- Eastern Europe & Central Asia  
- Latin America  
- Middle East & North Africa  
- Western & Central Europe & North America  

 Project Structure

📁 Global_HIV_Data_Project
│
├── 📄 2025 Global HIV Data.odt        # Source dataset
├── 📄 Global_HIV_Data_Project.ipynb   # Main Jupyter notebook
├── 📄 Global_HIV_Data_Project_Report.docx  # 10-page written report
├── 📄 README.md                       # Project documentation
├── 📄 Global_HIV_Data_Cleaned.csv     # Cleaned dataset
├── 📄 Regional_HIV_Data_2024.csv      # Regional dataset
└── 📊 Outputs/
├── Global_Trends.png
├── Adults_vs_Children.png
├── ART_Funding.png
├── Regional_BarChart.png
├── Static_Map.png
└── Interactive_Map.html

 Visualizations Included

1. Global HIV Trends (2000–2024)
   Line graph showing people living with HIV, new infections, and deaths.

2. Adults vs Children Infections  
   Comparison of infection rates by age group.

3. ART Access and Global Funding  
   Dual-axis graph illustrating growth in ART and resources.

4. Regional HIV Overview (2024)  
   Bar chart comparing HIV metrics across regions.

5. Correlation Matrix
   Heatmap of relationships between major variables.

6. Geographical Maps  
   - *GeoPandas Static Map* — color-coded continents by HIV prevalence.  
   - *Plotly Interactive Map* — hoverable country-level insights.

 Geographical Map Prompt

> “Behind every color on this world map lies a story of progress and perseverance.  
> Each region represents not just data, but the global effort to end HIV — a journey of awareness, treatment, and hope.”

---

How to Run the Project

1. Install Required Libraries
```bash
pip install pandas matplotlib seaborn plotly geopandas
````

2. Run the Notebook

Open in Jupyter Notebook or Google Colab:

```bash
jupyter notebook Global_HIV_Data_Project.ipynb
```

 3. Execute Step-by-Step

Run each code cell sequentially to generate graphs, summaries, and maps.

---

🗺️ Insights Summary

| Indicator              | 2000  | 2024  | Change  |
| ---------------------- | ----- | ----- | ------- |
| People Living with HIV | 27.9M | 40.8M | ↑ 46%   |
| New HIV Infections     | 2.9M  | 1.3M  | ↓ 55%   |
| AIDS-Related Deaths    | 1.8M  | 0.63M | ↓ 65%   |
| People on ART          | 0.37M | 31.6M | ↑ 8400% |

---

🧩 Key Findings

* HIV infections and deaths are **declining globally**, but remain concentrated in Africa.
* **ART expansion** has dramatically reduced mortality.
* **Funding fluctuations** may affect future progress.
* **Geospatial mapping** offers clear visual understanding of regional disparities.

---

🧠 Future Work

* Integrate **real-time HIV data** from WHO/UNAIDS APIs.
* Apply **machine learning models** to predict future HIV trends.
* Develop an **interactive web dashboard** for policymakers.

---

 🏁 Conclusion

This project demonstrates how **data visualization + geospatial mapping** can turn raw numbers into meaningful health insights.
By merging data, geography, and technology, we uncover a hopeful story of progress — a world moving steadily toward the end of HIV.

---

 📚 References

* UNAIDS (2025). *Global HIV & AIDS Statistics – 2025 Fact Sheet.*
* WHO Global Health Observatory (2024).
* Python Data Science Libraries: *Pandas*, *Matplotlib*, *Seaborn*, *Plotly*, *GeoPandas*.

© 2025 Immanuel King’e Goko. All Rights Reserved.
