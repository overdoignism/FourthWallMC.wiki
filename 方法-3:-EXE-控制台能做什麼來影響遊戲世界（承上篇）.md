
## 承上一章  
EXE 控制台也可以注入 MCS 指令。
setup > Management tab > EXE side... 請勾起來。  
這樣任何從 EXE 控制台來的文字，行首有 ~ (Tilde，波浪符， U+007E) 都會變成命令。

## 命令列表  
**~xxxx..** - 送 xxxx.. 命令到 MCS。  
**&#126;+gt(etc.),xxxx..** 取得世界資訊的指令    
**&#126;&#42;0;0;0;0** - 4WMC Wrapper 狀態設定   
第1位 - 設定遠端遙控介面 &nbsp;&nbsp;**0=正常&nbsp;&nbsp;&nbsp;1=PASS&nbsp;&nbsp;&nbsp;2=BUSY**&nbsp;&nbsp;&nbsp;  
第2位 - 設置 EXE flood way.&nbsp;&nbsp;**0=無&nbsp;&nbsp;&nbsp;1=MC←EXE&nbsp;&nbsp;&nbsp;2=MC→EXE**  
第3位 - 設置 EXE Back mode.&nbsp;&nbsp;**0=whisper&nbsp;&nbsp;&nbsp;1=say**.  
第4位 - 設置 Burst mode&nbsp;&nbsp;**0=關閉&nbsp;&nbsp;&nbsp;1=啟用**.  
你可以用空字串來跳過不想改變的設置，例如 0,1,,1 。

## 取得世界資訊的指令
**gt** - 取得 tickets，只須要世界名稱。  
格式範例: _**&#126;&#42;gt,overworld**_  
**gl/gb** - 取得 locate/locatebiome。  
格式範例: _**&#126;&#42;gl,positioned 500 100 500;the_nether;bastion_remnant**_  
這有三個部分:   
_"positioned 500 100 500"_ - 座標。你也可以使用 "as playerID", 請參閱 Minecraft execute 指令。  
_"the_nether"_ - 世界名。用不到時請留空。 (使用 ;; 來留空)  
_"bastion_remnant"_ - 你尋找的目標。請參閱 Minecraft ID。  
回傳值像是 "5,~,-26;300" ，代表 "x,y,z;距離"。 如果回傳 "-1" 或其他值代表命令失敗。

## Raw read 指令 (進階功能)
你可以送一個命令到MCS並設置過濾器來讀回。  
使用方式:&nbsp;&nbsp; **_~+rr,filter1;filter2;fail filter;command_**  
ex. _rr,following entity;playerID;No entity was found;execute run data get entity playerID get entity playerID_  
_"following entity"_ 過濾條件1，  
_"playerID"_ 與過濾條件2，兩者皆符合時就會傳回值。如果用不上時可以留空(用 ;;)。  
_"No entity was found"_ 失敗條件(較優先)，會立即失敗。  
_"execute run data get entity playerID get entity playerID"_ MCS指令。  
傳回錯誤值: **-1:** 沒有 **-4:** 失敗條件觸發 **-5:** 命令格式錯誤。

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
