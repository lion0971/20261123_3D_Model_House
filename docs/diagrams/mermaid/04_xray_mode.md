```mermaid
flowchart LR
    A[點擊離開遊戲] --> B[exitApp]
    B --> C[解除 PointerLock]
    B --> D[停止動畫迴圈<br/>isAnimating =<br/>false]
    B --> E[寫入仍在出水的<br/>濾心用量]
    B --> F[renderer.dispose]
    B --> G[顯示結束畫面]
    G --> H[葉子搖晃與<br/>魚群游動]
 ```