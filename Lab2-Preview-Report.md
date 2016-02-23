# **Lab2 Preview Report**

## **Topics**
* booting the process of an embedded linux system

## **booting the process of an embedded linux system**

* **introduce**                         

Kermit協議是一個數據通信的標準，用於PC之間傳輸文件。       
Bootloader為開機第一個執行的開機載入程式，通常並沒有限定要用何種Bootloader，X86平台上有LILO、GRUB等，ARM平台上則有U-Boot、VIVI等。   
TFTP是一個簡單，因循守舊，文件傳輸協議，它允許一個客戶端用來獲取寫一個文件到遠程主機。它的一個主要用途是在從啟動節點的早期階段局域網。  
kernel為主要的核心程式，實現大部份linux system核心函式，其中例如sched.c。和CPU族系結構相關的程式在arch/CPU_Name/kernel中。     
rootfs->Root Fils System。在建構Root File system時，會在Host，也即是標準Linux平台上，建立一個自訂目錄，以這個目錄作為開發未來目標板根檔案系統的根目錄。

這次lab我們利用kermit、U-Boot來對itrogen6X板子啟動embedded linux system。
安裝了kermit最主要的目的是能讓兩台terminal互相溝通，之後便能讓U-boot讓主機直接控制板子。
將U-boot的安裝檔及更新檔藉由host端下載下來，再使用gparted (硬碟分割軟體) 切割Micro SD card，把下載好的檔案放到Micro SD card中，並插入itrogen6X板子中，用kermit溝通板子及host端。
安裝完TFTP並設定好自動執行TFTP的一些指令。
最後便可以嘗試遠程登錄IP，確認網路連線。

* **Related parts of our lab**

本次的實驗要求在Ubuntu上架設TFTP的伺服器，在SD card上安裝kernel和rootfs file，目的是讓我們用不同的方式開機。

* **Questions about the topic or our lab**

為何每次重新開機就要洗掉之前寫入的設定?