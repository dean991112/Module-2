# T03 東涌村落 QGIS 點圖層 — 交付與操作說明

更新：2026-11-30　｜　覆蓋：D02–D10（D01 老師說不用處理）
坐標系統：**WGS84（EPSG:4326）**，十進制度，可直接匯入 QGIS。
本版把「文字分析結果」和「VOSviewer 網絡連結」併入村落點圖層，並補上**東涌康樂中心**的（近似）GIS 點。

---

## 1. 交付檔案

| 檔案 | 內容 | 用途 |
|---|---|---|
| `T03_village_coordinates_QGIS.csv` | **9 個點**的 WGS84 坐標 + keywords / collocates / vosviewer_url / theme + 來源 + 交叉核對 + 可信度 | QGIS「加入分隔文字圖層」，X=`lon_wgs84`、Y=`lat_wgs84`、編碼 UTF-8 |
| `T03_places_QGIS.geojson` | 同上 9 點（已含坐標與全部屬性） | 直接「加入向量圖層」，無需設 X/Y |
| `T03_關鍵詞與共現分析.md` | 3 keywords／5 collocates 全表、村際差異、中文分詞與停用詞處理、VOSviewer 網絡建法 | 作業的文字分析與方法說明 |
| `T03_VOSviewer/` | 7 村的 VOSviewer JSON、`*_map.txt` + `*_network.txt`（桌面版）、`index.html`、`server.py` | 網絡檔與線上版連結 |
| `上嶺皮村.txt` … `龍井頭村.txt`、`東涌康樂中心.txt` | 9 份 clean text（只用人工轉錄／gold 頁） | 匯入 Voyant / 重跑分析的原始語料 |

> 9 個點 = 7 個做了文字分析的村 + 藍輋村 + 東涌康樂中心。後兩者依你指定**不做 keywords/collocates**，但保留 GIS 點。

---

## 2. 欄位字典（CSV / GeoJSON 屬性）

| 欄位 | 說明 |
|---|---|
| `file` / `village_cn` / `village_en` | 田野編號、村落中文名、英文名 |
| `lat_wgs84` / `lon_wgs84` | WGS84 坐標（CSV）；GeoJSON 用 `[lon, lat]` |
| `keywords` | 3 個關鍵詞，`、` 分隔；藍輋村／東涌康樂中心留空 |
| `collocates` | 5 組搭配詞，`＋` 表詞對、`；` 分組；藍輋村／東涌康樂中心留空 |
| `vosviewer_url` | 該村 VOSviewer Online 網絡連結（真實可用，見 §5）；無分析者留空 |
| `theme` | 該村內容重點一句話，用來解釋差異 |
| `primary_source` / `crosscheck` | 坐標主來源、交叉核對 |
| `confidence` | 高／中／低（近似） |
| `note` | 受訪者、資料問題、不確定性聲明 |

---

## 3. QGIS 操作

### 3.1 匯入
- **CSV**：圖層 → 加入圖層 → 加入分隔文字圖層 → 選 `T03_village_coordinates_QGIS.csv`，編碼 `UTF-8`，X 欄 `lon_wgs84`、Y 欄 `lat_wgs84`，幾何 CRS `EPSG:4326`。
- **GeoJSON**：直接把 `T03_places_QGIS.geojson` 拖進 QGIS 即可。
- 想按可信度分色：`confidence` 欄位做「分類」符號；東涌康樂中心會自動落在「低（近似）」一類，圖上可一眼看出它與其他點的差別。

### 3.2 Map Tips（滑鼠懸停顯示 Keywords 與 Collocates）
圖層右鍵 → **屬性 → 顯示 (Display)** → Map Tip 選「HTML」，貼入：

```html
<div style="font-family:'PingFang TC','Microsoft JhengHei',sans-serif;font-size:13px;line-height:1.5">
  <div style="font-size:15px;font-weight:700;margin-bottom:4px">
    [% "village_cn" %] <span style="font-weight:400;color:#777;font-size:12px">([% "file" %])</span>
  </div>
  <div><b>Keywords：</b>[% "keywords" %]</div>
  <div><b>Collocates：</b>[% replace("collocates", '；', '<br>　· ') %]</div>
  <div style="margin-top:4px;color:#555">[% "theme" %]</div>
  <div style="margin-top:4px;color:#999">坐標可信度：[% "confidence" %]</div>
</div>
```

啟用工具列「顯示 Map Tips」後，指標移到任一村點即顯示該村的 3 個 keywords 與 5 組 collocates；藍輋村／東涌康樂中心兩欄為空，會自然顯示空白，符合「不做」的要求。

> 若 `replace()` 在你的 QGIS 版本報錯，把 Collocates 那行簡化為 `[% "collocates" %]` 即可，內容不變，只是不換行。

### 3.3 Open URL Action（點村點直接開 VOSviewer 網絡）
圖層右鍵 → **屬性 → 動作 (Actions)** → 新增一筆：

| 設定 | 值 |
|---|---|
| 類型 (Type) | **Open URL** |
| 描述 (Description) | `開啟 VOSviewer 詞語共現網絡` |
| 動作文字 (Action / URL) | `[% "vosviewer_url" %]` |
| 觸發 | 勾選「辨識要素時」／加入「動作」工具列 |

之後用「動作」工具點任一有分析的村點，瀏覽器會開出該村的 VOSviewer Online 網絡。藍輋村／東涌康樂中心的 `vosviewer_url` 為空，點了不會跳轉（這是刻意為之，因為沒有網絡）。

> 想避免對空值誤觸，動作文字可改用帶條件的版本：
> `[% if( "vosviewer_url" <> '', "vosviewer_url", '' ) %]`

---

## 4. 各點坐標與可信度

| file | 點 | 坐標（WGS84） | 可信度 | keywords |
|---|---|---|---|---|
| D02 | 上嶺皮村 | 22.278256, 113.937143 | 高 | 過繼、群英堂、問杯 |
| D03 | 下嶺皮村 | 22.277891, 113.935219 | 高 | 原居民、大王爺、侯王廟 |
| D04 | 黃家圍 | 22.276905, 113.934203 | 高 | 神位、耕種、問杯 |
| D05 | 藍輋村 | 22.273901, 113.926975 | 高 | —（依指定不做） |
| D06 | 石榴埔村 | 22.272800, 113.930840 | 高 | 妖精、移民、法術 |
| D07 | **東涌康樂中心** | **22.279875, 113.930852** | **低（近似）** | —（依指定不做） |
| D08 | 莫家村 | 22.270544, 113.929061 | 高 | 分家、祭祖、女婿 |
| D09 | 石門甲村 | 22.271081, 113.931542 | 中 | 鄉事委員會、海員、老人津貼 |
| D10 | 龍井頭村 | 22.276104, 113.934175 | 中 | 屋企人、作福、灶君 |

### D07 東涌康樂中心：位置不確定性聲明
- **它是設施，不是村落**：D07 是「東涌康樂中心管理員歐容」訪談，康樂中心屬新市鎮康體設施，非認可鄉村。你要求「單獨列一個」，本版已單獨成點並成檔（`東涌康樂中心.txt`）。
- **查到的資料**：地址「新界離島區**東涌牛凹**」（騰訊地圖 POI「東涌區康樂中心」，22.276883, 113.935708）；hkaddresses.com 佐證英文名 `TUNG CHUNG RECREATION CENTRE, ISLANDS DISTRICT`。
- **為何只能給近似點**：Nominatim、Overpass、OSM 及官方地名庫**都查不到這座設施的獨立坐標**；騰訊 POI 為 GCJ-02，換算 WGS84 後約 `22.279875, 113.930852`。地址所指「牛凹 Ngau Au」村參考點約 `22.276365, 113.927551`，與換算點相距約 515 m。
- **換算有驗證**：拿已核實的石榴埔村試算，騰訊原始點對真值誤差 501 m，經 GCJ-02→WGS84 換算後降到 128 m，證明騰訊坐標確為 GCJ-02、換算方向正確。
- **依作業要求**：無法確認精確位置者須**註明不確定性、不得憑空編造坐標**。故此點標為「低（近似，勿作精確定位）」，`note` 亦完整載明上述限制；若需更保守，可改用牛凹村參考點 `22.276365, 113.927551` 作區位示意。

---

## 5. VOSviewer 連結是怎麼來的（你問的那一步）

VOSviewer 線上版**不接受本機檔案**，必須給它一個「公開可讀的網路檔案網址」：

```
https://app.vosviewer.com/?json=<JSON 檔的完整網址>&simple_ui=true
```

本專案已把 7 份 JSON 發佈到公開站台，並組好 7 條可直接點的連結，寫進 `vosviewer_url` 欄位。例如上嶺皮村：

```
https://app.vosviewer.com/?json=https%3A%2F%2Ft03-village-vosviewer.app.workbuddy.host%2Fsheung-ling-pei.json%3Fsharecode%3DT3A5QUF5K2&simple_ui=true
```

**已驗證**：7 份 JSON 皆回 200；帶 `Origin: https://app.vosviewer.com` 時回傳 `access-control-allow-origin: https://app.vosviewer.com`，VOSviewer 前端可跨域載入；`app.vosviewer.com` 頁面回 200。也就是說 QGIS 的 Open URL Action 點下去是真的會開出圖，不是佔位符。

三種用法：
1. **QGIS 直接點**（推薦）：按 §3.3 設 Open URL Action，`[% "vosviewer_url" %]`。
2. **總覽頁**：開 https://t03-village-vosviewer.app.workbuddy.host/?sharecode=T3A5QUF5K2 ，每村一個「開啟 VOSviewer」按鈕 + 下載 JSON。
3. **桌面版 VOSviewer**（你已裝）：兩個途徑
   - 用 `T03_VOSviewer/<slug>_map.txt` + `<slug>_network.txt`：`File → Open → map/network`，或把兩個檔一起拖進視窗；
   - 或直接開該村的 `.json`（VOSviewer 支援 JSON 網絡）。桌面版想產生同一條線上連結，用 `File → Share` 上傳到雲端即可自動生成。

> 連結裡的 `?sharecode=T3A5QUF5K2` 是分享站台要求的參數，**不能省**；省了 JSON 會回 403。

---

## 6. Double check 結果（沿用前版，摘要）

1. **8 村確屬東涌**：香港規劃署《東涌新市鎮》列 16 條認可鄉村（上嶺皮、下嶺皮、黃家圍、龍井頭、…、牛凹、藍輋、石榴埔、莫家、石門甲），本表村落全在名單內。
2. **騰訊同名陷阱已排除**：黃家圍（屯門 22.3971,113.9840）、嶺皮村（北區 22.5126,114.1825）皆非東涌，未採用；石榴埔／石門甲等騰訊點為 GCJ-02 偏移，已換算或排除。
3. **兩個要留意的資料問題**：
   - 黃家圍 vs 龍井頭（D04/D10）共用居民代表選區，官方點僅差約 90 m、圖上幾近重疊；若要在圖上分開，龍井頭可改用村口巴士站實測點約 `22.2757, 113.9338`。
   - 石門甲（D09）中文維基 (22.2711,113.9315) 與 Wikidata (22.2690,113.9317) 差約 230 m，本表取中文維基值、標「中」。
4. **藍輋村（D05）**：標題括注「嶺背村」，是否上／下嶺皮另一寫法待核；坐標點本身可靠。語料僅 1 句人工轉錄，故不做 keywords/collocates。
