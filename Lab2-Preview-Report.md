# **Lab2 Preview Report**

## **Topics**
* booting the process of an embedded linux system

## **booting the process of an embedded linux system**

* **introduce**
    這次lab我們利用kermit、U-Boot來對itrogen6X板子啟動embedded linux system。Kermit協議是一個數據通信的標準，用於PC之間傳輸文件。安裝了kermit最主要的目的是能讓兩台terminal互相溝通，之後便能使用U-boot讓host直接控制板子，也就是達到俗稱的韌體功能。

* **Related parts of our lab**
本次的實驗要求在Ubuntu上架設tftp的伺服器，以及安裝核心資料在SD card上，便是為了讓我們以不同的方式開啟板子。前者為簡介中的第二種方法，透過網路從Ubuntu下載核心（但在系統電源關閉或是Reset之後就必須重新下載）；後者則是第一種方法

* **Questions about the topic or our lab**