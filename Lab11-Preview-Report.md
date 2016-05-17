# **Wireless XBee Communication**

## **Topics**

* Short range and low power wireless protocols (e.g., zigbee)
* AT commands

## **Short range and low power wireless protocols (e.g., zigbee)**

* introdution

  ZigBee（也稱紫蜂）是一種低速短距離傳輸的無線網路協定，底層是採用IEEE 802.15.4標準規範的媒體存取層與實體層。主要特色有低速、低耗電、低成本、支援大量網路節點、支援多種網路拓撲、低複雜度、快速、可靠、安全。

  IEEE802.15.4協定是IEEE802.15.4工作群組為低速率無線個人區域網（WPAN:Wireless Personal Area Network）制定的標準，該工作群組成立於2002年12月，致力於定義一種廉價的，固定、便攜或行動裝置使用的，低複雜度、低成本、低功耗、低速率的無線連線技術，並於2003年12月通過了第一個802.15.4標準。隨著無線傳感器網路技術的發展，無線傳感器網路的標準也得到了快速的發展。802.15.4標準定義了在個人區域網中通過射頻方式在裝置間進行互連的方式與協定，該標準使用避免衝突的載波監聽多址接入以方式作為媒體存取機制，同時支援星型與對等型拓撲結構。
  
  

* Related parts of our lab


  這次Lab會透過 ZigBee ( XBEE )建立 BB 車和電腦或是 Nitrogen6X 的通訊來做測試。
  
 
* Questions about the topic or our lab

  目前沒有


## **AT commands**

* introdution

  海斯命令集（Hayes command set；AT command set）原本是為了海斯智慧300數據機所開發的一種命令語言。這些命令集是由許多短的字串組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作。大部分的數據機都跟隨海斯命令集所制定的規則。AT命令為一組由ASCII組成的命令集，以兩個大寫英文字“AT”開頭故得名。最早被用於傳統數據機的設定。AT命令主要是透過主機端的serial 介面 (i.e. RS232) 下達包含裝置的初始化設定或資料的傳輸等的命令。


* Related parts of our lab

  這次Lab要用 AT command 測試 XBEE 的設定結果是否正確。

 
* Questions about the topic or our lab

  目前沒有