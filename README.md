# Operations Delay Analysis — Media (Regional Gujarati News Portal)

## 📌 Project Overview
Stage 1 of an operational delay analysis for a regional Gujarati news portal. Using Python in Google Colab, I generated a realistic 12,000+ row synthetic dataset simulating the newsroom editorial lifecycle (Assignment → Research → Writing → Editing → Publishing), cleaned the data, performed Exploratory Data Analysis (EDA), and validated findings with statistical testing.

## 📂 Repository Contents
| File | Description |
|---|---|
| `Stage1_DelayAnalysis_Media.ipynb` | Full Colab notebook: data generation, cleaning, EDA, statistical testing |
| `media_ops_cleaned.csv` | Final cleaned dataset (~12,000 rows) |
| `visual_summary_dashboard.png` | 4-panel visual summary dashboard |

## 🔍 Key Findings
- **Bottlenecks:** Research and Editing consume the most time on average.
- **Time-Based Delays:** Weekend stories and late-night assignments (10 PM – 5 AM) show severe turnaround spikes.
- **Format Impact:** Video and Live Blog formats have the highest delay outliers.
- **Statistical Proof:** Welch's T-Test confirmed weekend delays are statistically significant (**p-value < 0.00001**).

## 🧹 Data Cleaning Summary
- Removed duplicate `story_id` rows
- Standardized category text casing
- Imputed missing experience with median; filled missing categories with "Unknown"
- Removed impossible negative turnaround durations
- Converted all timestamps to `datetime` objects

## 🛠️ Tools Used
- Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`)
- Google Colab

## 🚀 How to Run
1. Open `Stage1_DelayAnalysis_Media.ipynb` in Google Colab.
2. Run cells sequentially from top to bottom.
3. The notebook will regenerate the dataset, clean it, produce the visual dashboard, and run the statistical test.
