```mermaid
---
config:
  themeVariables:
    fontSize: 22px
---
flowchart TD
    A[點擊水龍頭<br/> / 蓮蓬頭<br/> / 馬桶] --> B{目前是否出水}
    B -->|否| C[開啟管路材質<br/>水流粒子<br/>與音效啟動]
    C --> D[setFilterActive<br/>開始計時<br/>啟動超時計時器]
    B -->|是| E[關閉管路<br/>共用幹管需判斷<br/>是否仍被使用]
    E --> F[關水時寫入<br/>濾心用量]
    D --> G{持續出水}
    G -->|水龍頭濾心剩餘 < 5%| H[濾心低量警告<br/>寫入 filterAlerts]
    G -->|超過 1 分鐘| I[出水超時警告<br/>寫入 sessions]
    I --> J{使用者選擇}
    J -->|我知道了| K[重新計時<br/>之後每 10 分鐘<br/>再提醒]
    J -->|關閉水流| E
    I --> L[遠端 shouldClose] --> E
    H --> M{使用者選擇}
    M -->|已更換濾心| N[resetFilterUsage<br/>用量歸零]
    M -->|我知道了| O[關閉彈窗]

    classDef loading fill:#e0e7ff,stroke:#6366f1,color:#312e81,stroke-width:2px
    classDef decision fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef roaming fill:#ccfbf1,stroke:#14b8a6,color:#134e4a,stroke-width:2px
    classDef interaction fill:#e0f2fe,stroke:#0ea5e9,color:#0c4a6e,stroke-width:2px
    classDef menu fill:#f3e8ff,stroke:#a855f7,color:#581c87,stroke-width:2px
    classDef lighting fill:#ffedd5,stroke:#f97316,color:#7c2d12,stroke-width:2px
    classDef exitFlow fill:#ffe4e6,stroke:#f43f5e,color:#881337,stroke-width:2px
    classDef terminal fill:#dcfce7,stroke:#22c55e,color:#14532d,stroke-width:2px

    class A interaction
    class B,G,J,M decision
    class C,D roaming
    class E,F,L exitFlow
    class H,I menu
    class K loading
    class N,O terminal
```