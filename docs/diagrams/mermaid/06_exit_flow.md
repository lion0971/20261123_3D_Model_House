```mermaid
flowchart LR
    A[點擊離開遊戲] --> B[exitApp]
    B --> C[解除 PointerLock]
    B --> D[停止動畫迴圈 isAnimating = false]
    B --> E[寫入仍在出水的濾心用量]
    B --> F[renderer.dispose]
    B --> G[顯示結束畫面]
    G --> H[葉子搖晃與魚群游動]
    ```