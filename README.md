# Module 2 — T03 東涌村落訪談分析

1992 年東涌田野訪談（T03D02–D10）的文字分析、詞語共現網絡與 QGIS 地圖。

## 目錄結構
- `index.html` — VOSviewer 詞語共現網絡總覽頁（GitHub Pages 首頁）
- `vosviewer/` — 7 個村落的 VOSviewer 網絡 JSON（供 VOSviewer Online 讀取）
- `qgis/` — QGIS 工程（`T03_東涌村落.qgz`，雙擊開啟；底圖 OPM100_2025.tif、村落點 villages.geojson、效果圖 preview.png、打開說明）
- `texts/` — 9 份村落 clean text（人工轉錄／校对語料）
- `analysis/` — 關鍵詞與共現分析、QGIS 坐標說明
- `data/` — 村落坐標 CSV／GeoJSON、Gephi Nodes／Edges

## VOSviewer 連結
線上版語法：`https://app.vosviewer.com/?json=<本倉庫 JSON 的公開網址>&simple_ui=true`
啟用 GitHub Pages 後，JSON 位於 `https://<帳號>.github.io/Module-2/vosviewer/<slug>.json`。

## 村落（7 個有文字分析）
上嶺皮村、下嶺皮村、黃家圍、石榴埔、莫家村、石門甲村、龍井頭村。
（藍輋村、東涌康樂中心僅保留 GIS 點，不做 keywords/collocates。）

## QGIS
進入 `qgis/`，所有檔案放在同一資料夾，用 QGIS 開啟 `T03_東涌村落.qgz`。
底圖為地政署正射影像（EPSG:2326），村落點已配 Map Tips（懸停顯示 keywords/collocates）與 Open URL Action（點村點開啟對應 VOSviewer 網絡）。
