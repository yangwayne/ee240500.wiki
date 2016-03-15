# **Lab 5 Serial Data Capture with Web Integration**

## **Topics**

* Accelerometers
* Web framework like ruby on rails, django, etc.

## **Accelerometers**

* introdution

    Accelerometer是加速感測器，可以測量上的三個軸(如Android手機)的裝置的加速度，再從該加速度就可以得出該設備的傾斜或，知道裝置所處的狀況，和許多其它科學與工程系統一樣，Accelerometer與陀螺儀一同使用於慣性導引系統中。MEMS Accelerometer最常見於現代汽車的安全氣囊系統上，以偵測碰撞發生時車輛突然的減速度。

    Accelerometer的應用有很多種，例如piezoelectric effect，加速度計常見的檢測方法是電容檢測，而加速度與物體運動產生的電容變化有關，作用力導致物體發生位移，進而發生電容變化，將多個電極並聯可獲得更大的電容變化，並且能更容易檢測到位移。這種檢測技術的優點是精準度高、穩定度高、功耗低、結構簡單，以及不容易受雜訊及溫度波動的影響。

* Related parts of our lab

    這次實驗我們要用serial protocol從host上取得Accelerometer的感測數據，我們是利用串型通訊來傳輸數據，串行通信是指在計算機匯流排或其他數據通道上，每次傳輸一個位元數據，並連續進行以上單次過程的通信方式。

* Questions about the topic or our lab
  
    目前沒有

## **Web framework like ruby on rails, django, etc.**

* introdution

    主要在資料的保存和顯示，牽扯的複雜商業邏輯不多，特別適合這樣的開發方式。隨著Web 2.0和雲端風潮帶來越來越多的Web應用程式開發需求，網站軟體的規模開始增加，需要加入更多的商業邏輯和功能，這樣的開發方式，導致了整個專案的結構變得十分混雜，不利於團隊合作開發。要接手維護這樣的網站，常常會不知道如何閱讀及修改起，因為所有的商務邏輯與HTML混雜在一起，不同人開發就有不同的程式架構，缺乏程式文件是常有的事情，也不容易進行測試。於是我們有了Web開發框架的需求，引入完整的物件導向觀念和技術。而所謂的框架就是制定好了一套規範和慣例，讓開發者在該架構下來進行開發。

    非常多的Web框架都實踐一個叫做MVC的軟體架構設計模式，將軟體分成三個部分：
    * Model物件包裝了資料與商業邏輯，例如操作資料庫
    * View表示使用者介面，顯示及編輯表單，可內嵌Ruby程式的HTML
    * Controller負責將資料送進送出Model，處理從外界(也就是瀏覽器)來的HTTP Request請求，與Model互動後輸出View(也就是HTML)

    Ruby on Rails是目前網站開發框架中做前端(提供動態HTML給瀏覽器)應用伺服器最為成功和技術先進的。Ruby on Rails(官方簡稱為Rails，RoR非官方簡稱)是使用Ruby這套開放原始碼(採用MIT授權)、物件導向程式語言所開發的Web開發框架，主要用於開發資料庫網站應用程式。Rails是一套專業的開發框架，採用了MVC(Model-View-Control)模式、內建支援單元測試和整合測試、支援Ajax和RESTful介面、ORM機制，以及支援各種最新的業界標準像是HTML5、JQuery等等功能。

    Django 是一個用 Python 所寫的高階網頁框架，它可以讓人快速的開發實用又乾淨的網頁。Django 原是兩年前因應某一個線上新聞網站的運作開發而成的，它的設計主要是為了能處理密集的新聞資料，以及讓網站開發者可以在最短的時間內看到網站開發的內容。Django 最重要就是可以讓你快速開發一個高效能及精緻的網站。Django 自己有內附一個 HTTP server，使用者從瀏覽器透過 HTTP server 來要求資料時，server 會對照 urls.py 來找到相對映的 Python 程式來處理。在處理的過程當中，通常我們會讀某一個 template 檔，而此時 Django 就會將 template 所需要的資料都處理過後，再做回應。

* Related parts of our lab

    這次實驗利用Nitrogen6X和Ubuntu架設httpd server，並即時將sensor取得的數據建立在上面，應該就是Web Framework架設。

* Questions about the topic or our lab

    Web framework知道MVC運作的方式，但還是沒有一個完整的概念。
![](https://ihower.tw/rails4/images/intro-mvc-diagram.jpg)

    