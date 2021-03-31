**中文／English(below)**

# 為何我們移除了CPU與RAM的使用量顯示：
**因為不準確，且沒有意義。**

## CPU：
MC是一個單緒執行為主的程式，多緒執行只是輔助，在這樣的前提下，無法有效的利用全部的CPU核心。  
這意味著早在CPU滿載之前，系統就會開始發生卡頓。  
CPU核心數量越多，這樣的現象將越明顯。  
若使用了插件或模組就更難判斷，而這幾乎是沒有基準可言。  

## RAM：
MC是一個JAVA虛擬機程式，所以我只能看見虛擬機的用量，而非虛擬機內的用量。  
然而我們一般都會固定虛擬機的記憶體使用量，來最佳化系統性能。  
在這種狀況下，你只會看到一個變動幅度不大的數值。  

如果你想要觀察實際值，請不要使用NoGUI參數，並直接透過MC內建的GUI控制台來觀察，這是最佳方式。

## 結論：
既然這些指標沒有意義，那麼這些指標會帶來以下問題：  
1. 不必要的資源開銷、增加程式碼複雜度與維護困難。  
2. 低階系統指令，會降低相容性、平台可移植性。他們確實造成了ㄧ些隨機性的奇怪問題。  

所以我們最終決定，移除這些數值顯示。  
如果你有這方面的需求，我們建議採用更專業的工具來監視MC的資源耗用。

# Why do we remove the CPU and RAM usage indicators:
**Because it is not accurate, and there is no meaning.**

## CPU:
MC is a single-thread based program, multi-threaded execution only secondary, it can not effectively use all cores of CPU.  
This means the system could start lagging in low CPU usage.  
The more CPU cores are here, the more obvious this phenomenon.  
If you are using the plug-ins or modules, it is more difficult to determine, almost no benchmark.

## RAM:
The MC is a Java virtual machine program, so I can only see the total usage amount of virtual machine, not the MC itself.  
Especially, we usually set the memory usage of the virtual machine to optimize system performance.  
In this case, you will only see a value of a small change.  

If you want to observe the actual value, please do not use the NoGUI parameters and observe directly through the GUI console of MC, this is the best way. 

## Conclusion:
These indicators not only have meaningless, but also bring the following disadvantages:  
1. Unnecessary resource overhead, increase program code complexity and maintenance difficulties.  
2. The low-level system instructions, will reduce the reliability, and the program portability. It actually caused some random strange problems.  

So finally we decided to remove these indicators.
If you have this kind of requirement, we recommend using a more professional tool to monitor the resource consumption of the MC. 