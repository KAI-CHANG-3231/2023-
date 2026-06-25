# 2023 Taiwan Traffic Accident Analysis and Dashboard

## 專案簡介 / Overview

本專案整理 2023 年臺灣傷亡道路交通事故資料，並提供 Streamlit 儀表板與多種空間分析、路徑搜尋及導航警示功能。內容包含各縣市事故統計視覺化、事故資料欄位檢視、交通事故熱區分析，以及沿路徑搜尋鄰近事故點的演算法比較。

This project contains code and datasets for analyzing 2023 Taiwan road traffic accident records. It includes a Streamlit dashboard, geospatial analysis scripts, route-based accident search, and navigation warning demonstrations.

## Repository Contents / 專案內容

目前專案根目錄包含兩個壓縮檔：

| File | Description |
| --- | --- |
| `population-dashboard-master.zip` | Streamlit dashboard source code, pages, dependencies, cached route data, and algorithm performance result files. |
| `112年傷亡道路交通事故資料.zip` | 2023 Taiwan injury/fatality road traffic accident datasets, county boundary files, spatial analysis scripts, and generated map outputs. |

> Note: The files are kept as zip archives in this repository. Please unzip them locally before running the dashboard or analysis scripts.

## 功能特色 / Features

- 2023 年臺灣各縣市交通事故數量統計與互動式地圖。
- 事故資料欄位與變數內容檢視。
- 交通事故搜尋演算法比較，包括 buffer analysis、nearest neighbor、KD-tree、R-tree 等方法。
- 路徑導航與事故熱點接近警示示範。
- 空間分析與視覺化輸出，包含 DBSCAN、KMeans、KDE、HAC 等分析結果。
- 縣市邊界與臺灣行政區域地理資料，可支援事故分布圖與熱區分析。

## Installation / 安裝方式

1. 解壓縮程式檔：

   ```bash
   unzip population-dashboard-master.zip
   cd population-dashboard-master
   ```

2. 建議建立 Python virtual environment：

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   Windows PowerShell:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. 安裝套件：

   ```bash
   pip install -r requirements.txt
   ```

## Usage / 使用方式

在解壓縮後的 `population-dashboard-master` 資料夾中執行：

```bash
streamlit run streamlit_app.py
```

啟動後可在瀏覽器中開啟 Streamlit 應用程式。其他功能頁面位於 `pages/` 資料夾，例如：

- `Interactive_Map.py`：互動式地圖。
- `Search algorithm.py`：交通事故搜尋演算法比較。
- `navigation.py`：導航警示系統示範。
- `KD_tree_path.py`、`path.py`：路徑與搜尋相關功能。

部分功能可能會讀取大型 CSV、GeoJSON、OSM 或快取資料，初次執行可能需要較長時間。

## Dataset / 資料集

資料主要來自臺灣政府資料開放平台之 112 年傷亡道路交通事故資料。資料壓縮檔內包含：

- `112年度A1交通事故資料.csv`
- `112年度A2交通事故資料_*.csv`
- `2023年交通事故資料總檔.csv`
- `2023年交通事故資料總檔utf.csv`
- 縣市邊界 shapefile 與 GeoJSON 相關資料。
- 各縣市事故熱區、分群與密度分析輸出圖。

Dashboard source code also includes processed data files such as:

- `data/2023各縣市車禍統計.csv`
- `data/2023年交通事故合併檔.csv`
- `data/twcounty2010.5.json`

Data source reference:
[政府資料開放平台 - 112 年傷亡道路交通事故資料](https://data.gov.tw/dataset/167905)

## Notes / 注意事項

- 本專案包含大型壓縮檔與大型 CSV 檔案；若上傳至 GitHub，建議評估是否使用 Git LFS 或 GitHub Releases 存放大型資料。
- 部分路徑搜尋與導航功能可能需要網路連線以取得 OpenStreetMap 相關資料。
- 若在 Windows 執行，遇到中文檔名或 CSV 編碼問題時，請確認文字編碼設定為 UTF-8。
- 若部署至雲端環境，請確認記憶體容量足以載入大型事故合併檔。

## License / 授權

This repository does not currently include a formal license file. Please verify the usage rights of both the source code and the datasets before redistribution, publication, or commercial use.

本專案目前未提供正式授權檔。使用、再散布、公開發表或商業使用前，請自行確認程式碼與資料來源的授權條件。
