# **Lab3 Kernel Recompilation and Root Filesystem Modification**

## **Topics**
* Cross-compiler tool chains
* CMake

## **Cross-compiler tool chains**
* introdution

   在軟體開發中，toolchain是一系列用於製作軟體的工具，這些工具一般一個接一個地運用，一件工具的輸出輸入至下一件工具。一般包括用來編輯原始碼的文字編輯器，生成執行檔的編譯器及鏈接器，連接操作系統的函式庫，以及除錯器。

    cross-compiler編譯出來的不是相同平台，而是要執行在你的target平台上，例如ARM，所以Cross Compiler for ARM就是編譯出來的程式
得由ARM CPU才能執行，這次實驗就是利用x86的電腦環境來編譯，讓整個編譯過程更有效率。
   
* Related parts of our lab

    這個lab是為ARM安裝cross compiler，因為嵌入式板子上的原生平台(ARM)往往比一般的電腦效能低，安裝之後便可以在板子上跑gcc，再用lab1的helloworld.c來做測試，將 helloworld.c 交給 ARM GCC 編譯成 helloworld_arm ，使板子能夠執行。

* Questions about the topic or our lab

    `$PRJROOT/kernel`是拿來存kernel的來源代碼，和`$PRJSRC`差別在哪?

## **CMake**
* introdution

     CMake是個開源的跨平台自動化建構系統，它用組態檔控制建構過程（build process）的方式和Unix的Make相似，只是CMake的組態檔取名為CmakeLists.txt。Cmake並不直接建構出最終的軟體，而是產生標準的建構檔（如Unix的Makefile或Windows Visual C++的projects/workspaces），然後再依一般的建構方式使用。CMake可以編譯原始碼、製做程式庫、產生適配器（wrapper）、還可以用任意的順序建構執行檔。CMake支援in-place建構（二進檔和原始碼在同一個目錄樹中）和out-of-place建構（二進檔在別的目錄裡），因此可以很容易從同一個原始碼目錄樹中建構出多個二進檔。CMake也支援靜態與動態程式庫的建構。

    OpenCV主要C++編寫，可用於開發實時的圖像處理、電腦視覺以及模式識別程式。該程式庫也可以使用英特爾公司的IPP進行加速處理。

* Related parts of our lab

    這個lab我們要利用CMake來設定OpenCV的auto cross-compiler，並在板子上執行。

* Questions about the topic or our lab

    暫時沒有