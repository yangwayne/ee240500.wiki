# **Lab 4 NFS root for embedded development**

## **Topics**

* Network file systems 

## **Network file systems**

* introdution

    Network file system(NFS)為網路系統管理人員提供了網路檔案共享的方便機制。透過 NFS，主機可以「匯出」本地的磁碟為共享的網路磁碟，而其它被接受的客戶端則能夠使用這些共享磁碟上的檔案資源；NFS 客戶端可以和像一般磁碟一樣掛載這些網路磁碟，對其中的檔案執行輸出入、改變權限等等各種操作。NFS 網路檔案系統所提供的輸出入功能與本地磁碟仍有差異，譬如沒有辦法建立 memory-mapped 檔案，但基本上在大部分的使用狀況下都可以被視為與本地檔案系統同等的存在。NFS 網路磁碟系統最極端的應用就是無磁碟工作站；這種無磁碟工作站主機可以不需要任何本地的儲存裝置，完全透過 NFS 來存放執行所需的檔案資料。

    NFS 廣泛使用在以下的環境裡：

    1. Linux 叢集的工作資料共享。叢集是一組目的相同或類似的主機結合而成的群體單位。因為各主機的作用或目的相同，所以通常都需要分享 (處理) 共同的資料，此時就會在某一台主機上架設 NFS 來提供檔案服務，供其它節點主機使用。
    2. 網路版程式。有許多特別用途的套裝軟體會被我們安裝在 NFS 上面，統一管理。這是因為這些套裝軟體多半很貴，而且安裝需要特殊的知識，所以由管理者在主機上安裝完畢，再用 NFS 分享出來，讓客戶端共享使用。
    3. 檔案資源庫。組織內部或辦公室如果有很多台 Debian 的話，我們常常會在本地建立一個 apt 資料庫的映像，方便使用；這種 apt 映像就可以用 NFS 分享出來。其它譬如美工圖庫、影像、影片資料等資料，在多人團隊裡也可以用 NFS 進行資源分享。

    NFS須依賴於RPC（remote procedure call遠端程序呼叫）的協定來進行

* Related parts of our lab
    
    準備好掛載的資料夾/mnt/rfs，然後在host上設置NFS server，從板子端掛載NFS出口目錄，用rpm安裝prm package，掛載NFS指令，最後設置NFS root U-Boot的環境，設置完我們就可以用NFS目錄當作Nitrogen6X的根目錄系統，並用此根目錄系統開啟上面的相機。

    
* Questions about the topic or our lab

    目前沒有