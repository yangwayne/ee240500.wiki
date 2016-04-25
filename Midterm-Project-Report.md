# **Title**

  自動駕駛與停車系統

## **Objective**

  能在電腦開網頁連結Nitrogen6X 的 httpd server，並可以透過三軸加速器連結 Nitrogen6X 的 kl25_sensors操作車子。

## **Implement Methods**

  我發現kl25_sensors.c是不停透過./ kl25_sensors 0 /dev/ttyACM0從USB serial port 接收一段又一段的 buffer。先使用 memset 、read 、tcdrain 等指令進行接收正確 data 前的準備和等待，然後透過 sscanf 將正確 data buffer 傳給 data_x、 data_y、 data_z、 data_TSI 儲存值，在每進行完一次使用usleep(8000) 等待 buffer 傳遞。

  由於每寫一次儲存完文字檔，必須先讓 .html 進行讀取，因此使用 sprintf(filename, "%s%d\0", filebase, file_index)；的方式設 filebase = xdata. 且設 file_index 在0跟1中切換，使每次 for (i=0; i<sample; i++) 在 A 文件檔填完 sample 個 data 矩陣後，可以換B文件檔進行清空再寫，而在這時 .html 就可以先讀 A 文件的 sensor data 資料。


  
  而車子移動的code我都放在function Car_move()裡面，用三軸加速器的值來使車子圖前進，利用不斷刷新畫面來使車子看起來好像前進一般，當轉彎的時候則使用y值調整，並轉換個畫面，每當y超過一定的值，車子便會轉30度，但接下來遇到的問題就是移動不夠靈敏跟delay的問題。 

  delay 這個問題，在幾次嘗試和思索後，我了解是因為sample太大的關係，原kl25z_sensors.c將sample設為 =30，for完30個data buffer才做 fclose，而fclose() 後才表示寫入儲存完畢，.html 才收的到 data，如此就表示 .html 必須每接收完一個data 後轉換讀取檔案，必須等待kl25z_sensors.c 將30個矩陣做好處理寫入文件，才能再讀到新 data，如此就造成了至少 30 個傳送 buffer 時間的 delay，我僅需要一段最新時間的data讓我車子移動，因此我將sample改為 1，讓三軸加速器的變動能很快的反應在飛機的移動上。
  
