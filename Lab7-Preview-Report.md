# **Debugging and Profiling Techniques**

## **Topics**

* Source code debugger
* System emulator (e.g., QEMU)

## **Source code debugger**

* introdution

  Debugger指一種用於偵錯其它程式的電腦程式及工具。能夠讓程式碼在指令組模擬器（ISS）中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯。當開發的進度遇到瓶頸或找不出哪裡有問題時，這技術將是非常有用的。但是將程式運行在除錯器之下，這將比直接在運作的平台以及處理器上執行還要來得慢。

  Source code debugger是Debugger其中一種，即可以顯示出錯誤所在位置的原始碼，並使其於整合開發環境裡也能看見。除次之外還有symbolic debugger、low-level debugger、machine-language debugger這幾種除錯器。除錯器通常能夠在程式執行時擁有以下這些功能，例如單步執行（single-stepping）、利用中斷點（breakpoint）使程式遇到各種種類的事件（event）時停止（breaking）（一般用於使程式停止在想要檢查的狀態）、以及追蹤某些變數的變化。有些除錯器也有能力在想要除錯的程式在執行狀態時，去改變它的狀態，而不僅僅只是用來觀察而己。

* Related parts of our lab

  本次實驗用到GNU debugger，並且設立一些停止點(breakpoint)，print變數值，並在之中找bug，這次實驗要我們熟悉debugger以便往後運用。


* Questions about the topic or our lab

  目前沒有

## **System emulator (e.g., QEMU)**

* introdution

  Emulator為模擬器，其軟體稱為模擬軟體，是指主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機）能夠執行其他平台上的軟體。任何操作環境原則上可以模擬任何其他的操作環境，許多遊戲上都有此東西，像是任天堂、Wii等。

   QEMU有兩種主要運作模式：

  * User mode模擬模式，亦即是使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。而Wine及Dosemu是其主要目標。
  * System mode模擬模式，亦即是系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不同虛擬電腦。

* Related parts of our lab

  這次實驗會用到QEMU來模擬別的系統環境，用來執行程式並使用上面的debugger來為我們的程式進行debug。

* Questions about the topic or our lab

  相關資料不多可能還要多找找