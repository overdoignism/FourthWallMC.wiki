
## 承上一章  
CMD 控制台也可以注入 MCS 指令。
setup > Management tab > CMD side... 請勾起來。

這樣任何從 CMD 控制台來的文字，行首有 ~ (Tilde，波浪符， U+007E) 都會變成命令。

## 命令列表  
**~xxxx..** - 送 xxxx.. 命令到 MCS。  
**~+0** - 設置 CMD flood way 模式為 不使用。  
**~+1** - 設置 CMD flood way 模式為 MC←CMD。  
**~+2** - 設置 CMD flood way 模式為 MC→CMD。  
**~-0** - 設置 Server 為 normal 模式。  
**~-1** - 設置 Server 為 PASS 模式。  
**~-2** - 設置 Server 為 BUSY 模式。  
**&#126;&#42;0** - 設置 CMD 回傳結果預設 whisper 給發送者。  
**&#126;&#42;1** - 設置 CMD 回傳結果預設在 MCS 廣播。  
**~/0** - 設置 Burst 模式為 關閉。  
**~/1** - 設置 Burst 模式為 啟用。 

## 應用範例: MakeBridge.ps1 
我們有一個叫做 "MakeBridge.ps1" 的 PowerShell 腳本，他能做到這些事:  

1. 在遊戲世界內建一座橋。  
2. 你可以指定位置，方向，長度，以及是否進行隧道開鑿。
3. 在建造前進入 Burst 模式，並使用 MCS 指令 gamerule sendCommandFeedback false 來減少干擾訊息。  
完成後恢復。

如何做: 
1. 檢查 ID 有在 privilege 列表上， CMD side... 已勾選。  
2. 在遊戲中，可以測試一下你的 CMD 所在路徑。 用 /w yourID #dir 來確認，並切換到正確的路徑。
3. 用 F3 並記下 X Y Z 座標與朝向。
4. 指令範例:

**/w yourID #PowerShell -file MakeBridge.ps1 -x -16 -y 73 -z -199 -toward E -length 100 -MakeTunnel YES**

&nbsp;&nbsp;將範例換成你的參數，就這樣。你應該會看到一座橋被建造出來。

如果你想要進階資訊、或是編輯他，可以用任何文字編輯器來開啟 ps1 檔案。
順便一提，你也可以用任何程式語言來做到同樣的事情。

#### 附註:  
1. 最簡單的方法是用 bat 批次檔來呼叫，內容像這樣: 'powershell -file what.ps1'  
2. 你可以送入非拉丁語系文字，只要將 ps1 存成 BOM UTF-8 格式。  
但只有作業系統原生指定的語言能正常工作。 (這是控制台 stdout 的限制)  
