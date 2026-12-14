# ENSO 充放電振盪器 ENSO Recharge Oscillator

Jin (1997) 型充放電振盪器的隨機教學模型，單一自包含 `index.html`，零外部相依。**教學模型，非預報。**

## 功能
- ODE：`dT/dt = R·T + γh − εT³ + ξ(t)`、`dh/dt = −αT − r·h`（時間單位：月）。
- ξ 為 Ornstein–Uhlenbeck 隨機風場（τ=1.5 月），種子 RNG（mulberry32 + Box–Muller）可重現；RK4＋OU 精確更新，dt=0.05 月。
- 參數滑桿：R、γ、α、r、σ、ε、年數、種子；阻尼型／自激型／關噪聲預設。
- T–h 時間序列（含 ±0.5°C 示意事件門檻與事件標記）、T–h 相平面充放電迴圈。
- 統計：線性週期與特徵值、T 標準差／偏態、聖嬰／反聖嬰事件數與平均間隔、h 領先 T 的最大落後相關。
- `window.__app` 暴露 simulate、linearModes、findEvents、eventStats、lagCorrelation 等供測試。

## 免責聲明
非營利教育用途之教學模型，非預報。兩變量、參數與事件門檻皆為示意，無季節鎖相與空間結構；輸出不可用於真實 ENSO 預測或任何決策。
