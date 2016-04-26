# **Introduction to Linux device drivers**

## **Topics**

* Linux device driver
* GPIO and I2C


## **Linux device driver**

* introdution

  Linux下的驅動程式裝置有三種基本類型：字元裝置，塊裝置和網路介面。往上層支援 Linux kernel 所提供的 Virtual File System 層，並藉此實作 system calls。使用者可透過 system call interface 與 device driver 溝通。Virtual device driver 的目的在於善用 Linux 的 APIs 來設計機制 (mechanism) 與行為 (behavior) 良好的驅動程式。往下層使用 Linux kernel 所提供的 device interface 來存取並控制實體硬體裝置。Physical device driver 則是討論「如何透過 I/O port 或 I/O memory」來控制裝置，也就是與晶片組的溝通。

* Related parts of our lab

  scull（Simple Character Utility for Loading Localities，區域裝載的簡單字符工具）的驅動程序編寫，來學習Linux設備驅動的基本知識，scull可以為真正的設備驅動程序提供樣板。我們此實驗要在linux 上面試scull device驅動程式。

* Questions about the topic or our lab

  目前沒有


## **GPIO and I2C**

* introdution

  GPIO，通用型之輸入輸出（General Purpose I/O）的簡稱，功能類似8051的P0—P3，其接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO），如當clk generator, chip select等。既然一個引腳可以用於輸入、輸出或其他特殊功能，那麼一定有暫存器用來選擇這些功能。對於輸入，一定可以通過讀取某個暫存器來確定引腳電平的高低；對於輸出，一定可以通過寫入某個暫存器來讓這個引腳輸出高電平或者低電平；對於其他特殊功能，則有另外的暫存器來控制它們 。

  I²C（Inter-Integrated Circuit）積體電路匯流排，它是一種串列通訊匯流排，使用內送流量備援容錯機制從架構，由飛利浦公司在1980年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。I²C參考設計中，使用7位或10位（取決於所使用的裝置）位址空間。普通I²C匯流排速度為100 kbit / s的標準模式和10 kbit / s的低速模式，但任意低時脈也是允許的。 I²C的最新修訂可以承載更多的節點，並以更快的速度執行[b]。這些速度被更廣泛地使用在嵌入式系統中而不是PC上。I²C也有其他的特性，例如16位元尋址。

* Related parts of our lab
  
  我們此次實驗透過GPIO來控制Nitrogen6X上面的按鈕和LED。device node對應於一個操作系統的資源的kernel分配的。Unix通過識別這些資源主要號碼和輔號碼，都儲存為一個的結構的一部分的node。

* Questions about the topic or our lab

  DIDO板子是做什麼用的?