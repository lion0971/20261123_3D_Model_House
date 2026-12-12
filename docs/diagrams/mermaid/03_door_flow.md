```mermaid
flowchart TD
    A[靠近門] --> B{距離內}
    B -->|DOOR_HINT_DEVICES| C[顯示按門開關提示<br/>全域只顯示一次]
    B -->|一般門| D[顯示方向指示器<br/>被牆遮擋則隱藏]
    C --> E[點擊門]
    D --> E
    E --> F[toggleDoor<br/>切換開關並連動門]
    F --> G[門動畫]
    F --> H[按門開關<br/>提示全域關閉]
    F --> I{首次開啟觸發門}
    I -->|是| J[氣候提示溫濕度<br/>與冷氣除濕建議]
    ```