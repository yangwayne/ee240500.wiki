# **Qt Programming and OpenCV**

## **Topics**

* OpenCV or image processing libraries
* QT or GUI framework

## **OpenCV or image processing libraries**

* introdution

  OpenCV的全稱是Open Source Computer Vision Library，是一個跨平台的電腦視覺庫。OpenCV是由英特爾公司發起並參與開發，以BSD授權條款授權發行，可以在商業和研究領域中免費使用。OpenCV可用於開發實時的圖像處理、電腦視覺以及模式識別程式。該程式庫也可以使用英特爾公司的IPP進行加速處理。
  

* Related parts of our lab

  電腦視覺的領域中包含以下幾項分支：

  場景重建（Scene Reconstruction）：試著透過多張場景畫面或影片片段來重建目標的場景，場景重建主要是針對建立三維空間場景為主（立體場景）

  事件偵測（Detection）：針對目標物是否在畫面中做偵測，並回應告知

  識別（Recognition）：從影像中透過影像的處理與擷取影像特徵，做統計分析識別出目標物體

  目標追蹤（ Tracking）：偵測影片中的目標移動物並追蹤此物體目標

  影像恢復（Image restoration）：把一些不清晰的影像或模糊影像試著還原成原圖或是使影像清晰
 
  皆可用OpenCV完成。 
 
* Questions about the topic or our lab

  目前沒有


## **QT or GUI framework**

* introdution

  Qt是一個跨平台的C++應用程式開發框架。廣泛用於開發GUI程式，這種情況下又被稱為部件工具箱。也可用於開發非GUI程式，比如控制台工具和伺服器。Qt使用於OPIE、Skype、VLC media player、Adobe Photoshop Elements、VirtualBox。
  


* Related parts of our lab

  Qt Graphics View 的架構，基本上主要有三種元件：Scene（場景）、View（顯示區域）、Item（場景內的物件），他 們的型別分別是 QGraphicsScene、QGraphicsView 和 QGraphicsItem；同時，也都可能包含其他繼承出來的衍生型別的物件。
而這三者的功能，則大致如下：

  Scene（QGraphicsScene）
整個要顯示的場景，它提供了一個標準的介面，來配置、管理場景內的所有物體（item）。
Qt 預設會採用 Binary Space Partitioning Tree（BSP Tree）來做物件的管理，號稱既使 scene 裡面有上百萬個 item 也可以即時地顯示、互動。

  View（QGraphicsView）
  實際用來顯示 scene 的 Qt 元件，它本身不包含 item 的資料、而僅只是根據 scene 把所配置好的 item 呈現出來。他也有提供基本的卷軸功能、可以快速地用在大型的 scene 上；如果進一步透過設定 View 的參數，也可以做到縮放、移動等顯示上效果。
而在使用上，一個 scene 可以有多個不同的 view，也就是可以設定多組不同的視角、來觀看同一組資料。另外，View 也包含了處理使用者操作、把這些指令轉譯給 scene 的功能。
Item（QGraphicsItem）


  scene 裡面最基本的單元，在 Scene 裡面的物體，都必須要繼承自 QGraphicsItem 這個基礎型別；這些 item 可以支援鍵盤滑鼠的互動、拖曳、item 間的群組、以及 item 間的碰撞偵測等功能。


  Qt 本身已經內建了許多不同基礎的 item，有需要也可以自行定義出新的 item 來使用。當然，有必要的話，也是可以建立 item 的群組的（QGraphicsItemGroup）
 

 
* Questions about the topic or our lab

  目前沒有