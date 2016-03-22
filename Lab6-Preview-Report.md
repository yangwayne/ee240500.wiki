# **Building a Root File System**

## **Topics**

* Root file system build tools (do not limited to Linux or Yocto)

## **Root file system build tools (do not limited to Linux or Yocto)**

* introdution

    Yocto Project ( Yocto 專案) 是一個用來協助建立 Linux 嵌入系統的專案，Yocto 專案包含建立客製 Linux 發行版本的各種工具，可以讓對 Linux 嵌入系統不熟的人也可透過這個工具來建立自已的Linux 發行版本。Yocto Project是一個開源項目，由Linux Foundation主導並被嵌入式業界領導者所支持。Yocto Project與OpenEmbedded兼容，後者包括了許多開源項目的構建方法，可以作為Yocto Project的有效補充。Yocto Project提供基於社區測試的支持多種架構的鏡像。Yocto Project的優點如下：具有高質量的構建係統，平等地支持所有主流的嵌入式架構(ARM、Power PC、MIPS、x86(32＆64位))，緊密跟蹤許多上遊開源項目的最新發布版本，具有統一的Linux BSP格式和應用程序開發套件，還可輕鬆地實現從原型切換到商用嵌入式Linux產品。

* Related parts of our lab

    Bitbake決定 package 和 package 間的相關性，其實就是一般 rpm/deb/pkg 等 package management 系統在做的事。
    * 根據某些條件決定是否要安排某些 package。例如如果硬體有 TV out 那在開機時最好 show 一個 logo 出來。所以『有 TV OUT』這個條件就會把 logo 和 show_logo 加入系統之中。
    * 決定每一個 package 的版本及其它屬性。例如 logo 可能是 logo_intel 或是 logo_apple，至於是那一個，那條件可以很複雜。例如它可以由 COMPANY 這個變數來決定，如果它是 PC 那就用 logo_intel。如果它是 MAC 就用 logo_apple。如果它是其它的值，就用logo_openembedded 吧。
    * 如果生成 rootfs，是要一個目錄，一個tar file，一個 ext2 filesystem image 或是一個 jffs2 filesystem image。

    將自git上下載Yocto的分支版本，準備好並使用BitBake(功能類似於make)環境編譯core image。將新的kernel編譯完成後，再透過tftp傳入板子並重新開機。

* Questions about the topic or our lab

    目前沒有