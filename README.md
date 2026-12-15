# 台灣地標街景走路 Taiwan Landmark Street Walk

第一人稱 Three.js 街景步行：12 個台灣地標、每條約 40 分鐘散步路線，
街廓依 OpenStreetMap／Overture Maps 真實建築輪廓逐棟還原。
四語介面（繁體中文／English／日本語／한국어），招牌中文主名＋副標隨語系切換。

A first-person Three.js street walk through 12 Taiwan landmarks
(CKS Memorial Hall, Taipei 101, Jiufen, Longshan Temple, Ximending,
Dihua Street, Beitou, Tamsui, Shilin, Maokong, Yehliu, Taipei Bridge),
with city blocks rebuilt building-by-building from open map data.

台湾のランドマーク12か所を一人称で散歩できる Three.js 街景シーン。
中正紀念堂・台北101・九份・龍山寺・西門町など、各約40分の散歩ルート。

## 玩法 / How to play

- 下拉選單選景點，或拖拉進度／小地圖直接跳到想看的段落
- 自動散步：沿路線自動前進，可隨時接手
- 滑鼠拖曳環顧（仿 Street View）、WASD／方向鍵移動、手機觸控
- 每段散步搭配背景音樂，可靜音

## 技術 / Tech

- Three.js（MIT）即時渲染，單一 `index.html`
- 街廓資料離線編譯：Overture Maps 建築 footprint 17,830 棟、
  OpenStreetMap 道路 10,077 段，依路線串流載入
- 程序化人物／車輛／音樂，CC0 PBR 貼圖與環境光

## 資料與授權 / Data & licence

見 [ATTRIBUTION.md](ATTRIBUTION.md)。地圖資料 © OpenStreetMap contributors（ODbL）、
Overture Maps Foundation；貼圖 ambientCG／Poly Haven（CC0）。
本專案為非官方粉絲作品，與各景點管理單位無關；招牌為通用文字呈現。

## 誠實限制 / Known limits

- 核心地標為手作壓縮模型，街廓在核心外以真實座標對位，非等比測量模型
- 約六成建築無高度資料，樓高以面積推估；footprint 形狀與位置為真實資料
- 人物為風格化程序化模型，非擬真
