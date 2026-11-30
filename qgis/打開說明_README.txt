T03 東涌村落訪談地圖 — QGIS 工程  打開說明
==================================================

【如何打開】
1. 把整個資料夾解壓；所有檔案必須放在同一資料夾，請勿只拿走 .qgz。
2. 用 QGIS 開啟「T03_東涌村落.qgz」（本工程以 QGIS 4.2 製作，建議 QGIS 3.34 LTR 或更新版本）。
3. 打開後會自動縮放到東涌村落範圍。

【底圖】
OPM100_2025.tif — 香港地政總署正射影像，坐標系 Hong Kong 1980 Grid（EPSG:2326），
已內建地理參考，無需手動配準，QGIS 會自動與 WGS84 村落點對位。

【村落點圖層 villages.geojson】
9 個點 = 7 個有文字分析的村 + 藍輋村 + 東涌康樂中心。
顏色 = 坐標可信度：紅＝高、橙＝中、灰＝低（近似，僅東涌康樂中心）。
每點屬性含 keywords、collocates、vosviewer_url、theme、confidence 等欄位。

【滑鼠懸停顯示文字（Map Tips）】
選單「檢視 View → 顯示地圖提示 Show Map Tips」打勾，
滑鼠移到任一村點，即顯示該村 3 個 Keywords、5 組 Collocates 與內容重點。
（藍輋村、東涌康樂中心依作業要求不做 keywords/collocates，故該兩欄空白。）

【點擊開啟 VOSviewer 詞語共現網絡（Open URL Action，需連網）】
1. 用工具列「識別圖徵 Identify Features」點一村點；
2. 在右側結果面板下方「動作 Actions」區，點「開啟 VOSviewer 詞語共現網絡」；
3. 瀏覽器會開出該村的 VOSviewer Online 共現網絡。
（藍輋村、東涌康樂中心無網絡，故無連結。）

【線上總覽頁（可貼進 Reflection）】
https://t03-village-vosviewer.app.workbuddy.host/?sharecode=T3A5QUF5K2

【檔案清單】
T03_東涌村落.qgz    工程主檔（雙擊用 QGIS 開啟）
villages.geojson     村落點資料（工程以相對路徑引用）
OPM100_2025.tif      底圖正射影像（工程以相對路徑引用）
OPM100_2025.tif.aux.xml  影像統計輔助檔（加速顯示，可保留）
preview.png          效果預覽圖（可貼進 Reflection）
build_project.py     產生本工程的 PyQGIS 腳本（備查，一般不需使用）
打開說明_README.txt  本檔

【注意】
- 開啟網絡連結需要網際網路；若老師環境無網路，可改用 preview.png 與逐村網絡截圖佐證。
- 若老師的 QGIS 版本較舊而無法開啟工程，請回報，可另行提供相容版本。
