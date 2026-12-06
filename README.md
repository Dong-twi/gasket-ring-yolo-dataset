# 墊片與圓環物件計數資料集（Gasket & Ring Object Counting Dataset - YOLO 格式）

![總樣本數](https://img.shields.io/badge/總樣本數-1%2C000-blue)
![切分比例](https://img.shields.io/badge/Train%20%2F%20Val-800%20%2F%20200-brightgreen)
![物件類別](https://img.shields.io/badge/物件類別-3-green)
![標註狀態](https://img.shields.io/badge/標註狀態-待補齊（目前僅含影像）-orange)

本資料集為「墊片與圓環物件計數資料集」之 YOLO 訓練格式版本，採分層抽樣切分為訓練集（train）與驗證集（val），涵蓋分離（separated）與重疊遮擋（overlap）兩種場景條件，包含三種工業零件類別：black_gasket（黑色墊片）、black_ring（黑色圓環）與 white_ring（白色圓環）。

> 版本說明（v0.1）：目前壓縮檔僅包含切分好的影像與設定檔（labels/ 資料夾目前為空），標註檔將於後續版本補齊。

## 下載方式

1. 前往本倉庫右側的 Releases 頁面。
2. 下載最新版本的資料集壓縮檔 `yolo_dataset_v0.1.zip`（請勿下載系統自動產生的 Source code 壓縮檔，內無影像資料）。
3. 解壓縮後即可取得完整 `yolo_dataset/` 目錄。

## 目錄結構

- `yolo_dataset/images/train/`：800 張訓練影像
- `yolo_dataset/images/val/`：200 張驗證影像
- `yolo_dataset/labels/train/`：訓練集標註檔（待補齊，需與影像同名之 `.txt`）
- `yolo_dataset/labels/val/`：驗證集標註檔（待補齊，需與影像同名之 `.txt`）
- `yolo_dataset/data.yaml`：YOLO 資料集設定檔

## 檔名命名規則

所有影像皆依「群組 × 場景 × 數量級距」進行 80% / 20% 分層抽樣切分，檔名格式為：

`<群組名稱>-<場景條件>-<數量級距>-<流水號>.jpg`

範例：`black_gasket__black_ring-overlap-count_02-001.jpg`

- 群組名稱（`black_gasket__black_ring`）：影像中包含的零件組合（單類直接命名；雙類以 `__` 連接；`full_set` 代表同時包含全部三類）。
- 場景條件（`overlap`）：`separated`（物件無互相遮擋）或 `overlap`（物件堆疊或局部遮擋）。
- 數量級距（`count_02`）：該影像中的目標物件總數（`count_01` ～ `count_15`）。
- 流水號（`001`）：該分組內的樣本編號。

## 類別與 data.yaml 設定

- `0`: `black_gasket`（黑色墊片）
- `1`: `black_ring`（黑色圓環）
- `2`: `white_ring`（白色圓環）
<img width="3840" height="2880" alt="02" src="https://github.com/user-attachments/assets/b7ac1afc-8923-4604-a86c-0a6c6cc99931" />
<img width="3264" height="2448" alt="01" src="https://github.com/user-attachments/assets/3975b578-820e-4813-8450-ffe13d59f8cf" />
<img width="3264" height="2448" alt="01" src="https://github.com/user-attachments/assets/06ab7959-3ffa-4493-b473-b023606cd51f" />


`data.yaml` 內容如下：

```yaml
path: .
train: images/train
val: images/val

nc: 3
names:
  0: black_gasket
  1: black_ring
  2: white_ring
```

# 其餘圖片展示:
<img width="3840" height="2880" alt="01" src="https://github.com/user-attachments/assets/26c94763-6f81-43a8-926d-b35b73b14ad9" />
<img width="3840" height="2880" alt="07" src="https://github.com/user-attachments/assets/0189bef9-03c0-4476-81e0-3e7ef6d78d2f" />

## 📜 授權聲明 (License)

**僅限學術與非商業研究使用 (Academic & Non-Commercial Research Use Only)**

* 本資料集之影像與相關檔案**僅供學術研究、教學及非商業用途使用**。
* 未經作者明確書面授權，嚴禁將本資料集之任何部分用於商業用途、營利產品開發或公開再散佈。
* 若在您的學術論文或研究報告中使用了本資料集，請註明出處並引用本儲存庫。

本資料集感謝《教育部實作場域設備精進計畫-以人工智慧為基礎之精準檢測實作場域建置方案》經費補助
