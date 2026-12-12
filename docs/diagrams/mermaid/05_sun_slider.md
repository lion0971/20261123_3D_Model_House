```mermaid
---
config:
  themeVariables:
    fontSize: 22px
---
flowchart LR
    A["拖曳<br/>底部滑桿<br/>選擇一天中的時間<br/>0～100"] --> B["換算為時間進度0～1<br/>0＝日出、<br/>0.5＝正午、<br/>1＝日落"]
    B --> C["太陽高度角<br/>越接近正午越高"]
    C --> C1["最大仰角<br/>= 90° -<br/>|緯度 -<br/>太陽赤緯|<br/>夾在<br/>5°～85°"]
    B --> D["方位角<br/>沿日出<br/>→日落弧<br/>移動"]
    C --> E["光源強度 lerp 0→3.0<br/>依 elevRatio"]
    C --> F["色溫 dawn→<br/>noon<br/>曝光 0.2～1.2"]
    C --> G["環境光 environ-<br/>ment-<br/>Intensity<br/>0.4～1.0"]
    D --> H["太陽位置 Direc-<br/>tional-<br/>Light"]
    C --> I["燈泡目標<br/>亮度日夜<br/>交界開燈、<br/>正午熄燈"]
    I --> J["animate<br/>每幀<br/>插值燈泡"]
    A --> K["圓球亮度 0 太陽最亮，<br/>100 月亮最亮"]
    L["拖曳圓盤<br/>橘點日出 / 藍點日落"] --> D
    M["雙擊圓盤"] --> N["還原預設 +75° / -75°"] --> D
    O["載入時 applyDay-Night 套用初始值"] --> B

    classDef loading fill:#e0e7ff,stroke:#6366f1,color:#312e81,stroke-width:2px
    classDef decision fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef roaming fill:#ccfbf1,stroke:#14b8a6,color:#134e4a,stroke-width:2px
    classDef interaction fill:#e0f2fe,stroke:#0ea5e9,color:#0c4a6e,stroke-width:2px
    classDef menu fill:#f3e8ff,stroke:#a855f7,color:#581c87,stroke-width:2px
    classDef lighting fill:#ffedd5,stroke:#f97316,color:#7c2d12,stroke-width:2px
    classDef exitFlow fill:#ffe4e6,stroke:#f43f5e,color:#881337,stroke-width:2px
    classDef terminal fill:#dcfce7,stroke:#22c55e,color:#14532d,stroke-width:2px

    class A,L,M interaction
    class O loading
    class B,C,C1,D,K roaming
    class E,F,G,I lighting
    class H,J terminal
    class N menu
```