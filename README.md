# Global Trends and Correlation Between Income Per Capita and Life Expectancy

## About Me
大學一年級 ｜ 生命科學系學生 ｜ Python 初學者

你好！我是舒伃。我對生命科學、人類健康與環境永續議題很有興趣，目前正在學習如何運用 Python 進行資料清理、統計分析與視覺化，從真實數據中找出背後的規律與長期趨勢。

## My Question
隨著各國人均收入（GDP per capita）的長期變化，出生平均餘命呈現什麼樣的成長趨勢與邊際遞減現象？

## My Dataset
我使用了整合自 World Bank Open Data 與 Our World in Data 的跨國歷史資料集，涵蓋 2000 年至 2023 年各國的經濟與健康指標。整理後的資料存放在 [`data/income_lifespan.csv`](data/income_lifespan.csv)，欄位包含國家（entity）、國家代碼（code）、年份（year）、人均 GDP（gdp_per_capita）與出生平均餘命（life_expectancy）。

## Python Tools
- Python
- pandas（資料讀取、篩選、合併與統計計算）
- matplotlib（繪製散佈圖與歷年趨勢折線圖）

## Results
### Figure 1. GDP per capita and life expectancy in 2023
![GDP per capita vs. life expectancy](images/figure1_income_vs_lifespan.png)

在 2023 年的跨國資料中，人均 GDP（採對數座標呈現）與出生平均餘命呈現高度正相關。然而，數據也顯示出明顯的邊際遞減現象：當人均收入從低水準提升至中等水準時，平均餘命有非常顯著的躍升（從約 55～60 歲提升至 75 歲以上）；但當人均收入超過一定門檻後，壽命成長曲線趨於平緩，且部分高收入國家仍有明顯落差，說明高收入並非決定人類壽命的唯一因素。

### Figure 2. Life expectancy trends in selected countries (2000–2023)
![Life expectancy trends](images/figure2_lifespan_trend.png)

觀察臺灣（Taiwan）、日本（Japan）、美國（United States）、巴西（Brazil）與印度（India）自 2000 年至 2023 年的長期走勢，可以發現發展中國家（如印度與巴西）在 2000 至 2019 年間的壽命成長斜率明顯高於已開發國家，展現出強勁的追趕趨勢。臺灣與美國的平均餘命約在 77～80 歲之間，日本最高、印度最低。此外，2020 至 2021 年間受全球疫情衝擊，美國、巴西與印度的平均餘命皆出現顯著下滑，隨後在 2022 至 2023 年逐步回升，而日本整體走勢則相對平穩。

## Code I Can Explain
### 1. Read a CSV file
```python
df = pd.read_csv("data/income_lifespan.csv")
```
這行指令會讀取 data 資料夾中的 CSV 檔案，並將整個表格儲存成一個名為 df 的 pandas DataFrame，方便後續進行篩選與計算。

### 2. Filter a year and calculate a mean
```python
latest_df = df[df["year"] == 2023]
latest_df["life_expectancy"].mean()
```
第一行從資料表中篩選出 2023 年的所有國家資料；第二行選取 life_expectancy（出生平均餘命）這一欄，並使用 .mean() 計算全球各國的平均壽命。

### 3. Make a scatter plot with a log scale
```python
plt.scatter(latest_df["gdp_per_capita"], latest_df["life_expectancy"])
plt.xscale("log")
```
plt.scatter() 將人均收入放在 X 軸、出生平均餘命放在 Y 軸，每個點代表一個國家；plt.xscale("log") 則將 X 軸轉換為對數刻度，避免高收入與低收入國家數值差距過大而擠在一起，讓整體趨勢與邊際遞減現象更清楚。

## How I Used GenAI
在這個專案中，我將生成式 AI 當作程式學習與資料分析的輔助工具。當我在 Colab 嘗試直接讀取線上資料時，曾遇到欄位名稱不符的 KeyError 錯誤，且在繪製散佈圖時發現各國人均收入差距過大，導致資料點全部擠在左側難以判讀。我向 AI 詢問錯誤原因與圖表比例調整方式，並在理解程式碼邏輯後自行修改測試。

## What I Learned
我學會了在處理外部資料時要先檢查欄位名稱（df.columns）並清理缺漏值，也理解了當經濟數據跨度極大時，使用對數座標（plt.xscale("log")）能更客觀地呈現變項之間的真實趨勢。

## Notebook
[Open the Jupyter notebook](notebook/income_lifespan_project.ipynb)

## My Colab Notebook
[Open in Colab](https://colab.research.google.com/github/aanniiee54321-hue/0153B011/blob/main/notebook/income_lifespan_project.ipynb)

## Project Demonstration Video
示範影片：[video/project_demo.mp4](video/project_demo.mp4)
