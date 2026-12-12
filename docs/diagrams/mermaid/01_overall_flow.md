```mermaid
---
config:
  themeVariables:
    fontSize: 22px
---
flowchart TD
    A(["開啟網頁"]) --> B["載入畫面<br/>並行載入<br/>建築與管路 GLB"]
    B --> C["buildScene<br/>組裝場景<br/>分類 mesh、<br/>建立互動物件"]
    C --> D["上帝視角預熱<br/>shader"]
    D --> E["finish-<br/>Loading<br/>顯示說明框<br/>與點擊提示"]
    E --> F{"點擊畫面"}
    F -->|桌機| G["controls.<br/>lock<br/>進入第一人稱漫遊"]
    F -->|手機| H["mobile-<br/>Lock<br/>進入<br/>觸控漫遊"]
    G --> I["漫遊中"]
    H --> I
    I --> J{"使用者操作"}
    J -->|WASD / 單指前進| K["移動與碰撞<br/>樓梯軌道"]
    J -->|滑鼠 / 單指滑動| L["環顧視角"]
    J -->|點擊水龍頭 / 門| M["互動處理"]
    J -->|雙擊畫面| N["開啟選單"]
    J -->|拖曳底部滑桿| O["日夜變化<br/>燈泡明暗"]
    J -->|ESC| P["解鎖<br/>顯示點畫面繼續"]
    J -->|離開遊戲按鈕| Q["exitApp"]
    K --> I
    L --> I
    M --> I
    O --> I
    P -->|點畫面完成| G
    N --> R{"選單"}
    R -->|開啟透視模式| S["透視模式"]
    R -->|關閉選單| I
    S --> I
    Q --> T["寫入<br/>濾心用量<br/>釋放 Renderer"]
    T --> U(["結束畫面<br/>與環境動畫"])

    classDef loading fill:#e0e7ff,stroke:#6366f1,color:#312e81,stroke-width:2px
    classDef decision fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:2px
    classDef roaming fill:#ccfbf1,stroke:#14b8a6,color:#134e4a,stroke-width:2px
    classDef interaction fill:#e0f2fe,stroke:#0ea5e9,color:#0c4a6e,stroke-width:2px
    classDef menu fill:#f3e8ff,stroke:#a855f7,color:#581c87,stroke-width:2px
    classDef lighting fill:#ffedd5,stroke:#f97316,color:#7c2d12,stroke-width:2px
    classDef exitFlow fill:#ffe4e6,stroke:#f43f5e,color:#881337,stroke-width:2px
    classDef terminal fill:#dcfce7,stroke:#22c55e,color:#14532d,stroke-width:2px

    class A,U terminal
    class B,C,D,E loading
    class F,J,R decision
    class G,H,I roaming
    class K,L,M interaction
    class N,S menu
    class O lighting
    class P,Q,T exitFlow
    ```