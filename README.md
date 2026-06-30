窗口：物推部 世芬

**資料來源：**SQ-理貨揀次資料查詢-發貨單揀次資料撈取

**selenium自動化：** 程式放置在172.17.11.20的D:\schedule，名稱為Low-Temperature-Secondary-Distribution-DC名稱.py，沒有帶DC名稱的是林口，共八隻程式，資料下載後會寫入postgresql

**環境：**容器設置於172.17.11.240 jupyter_chi2 容器中

**資料夾：**/OC

**模型維度：**品項數、大小檔期、最高溫、最低溫、星期別、國定假日、工作日、雨量

**資料區間：**2023/1/1~推估當天

**資料抓取selenium排程：**

| DC     | 資料抓取時間 |
| ------ | ------ |
|  RF  |  3:10  |
|  LC  |  3:05  |
|  BD  |  2:55  |
|  DS  |  3:00  |
|  DD  |  3:25  |
|  YL  |  3:20  |
|  YT  |  3:15  |
|  HT  |  2:50  |

**天氣預報相關selenium排程：**

1. 天氣預報 每天1:00  執行程式為172.17.11.20的D:\schedule\weather_forecast.py，寫入至postgresql
2. 天氣預報api 每天3:30  執行程式為172.17.11.20的D:\schedule\weather_forecast.py，寫入至postgresql
3. 雨量 每天8:00  執行程式為172.17.11.20的D:\schedule\weather_rain_crawler.py，寫入至postgresql


**預估排程：**
每天3:35、一次呈現未來6天(不包含當天)

35 03 * * * python3 /OC/chronos2_alldc_raining_0302.py >> /OC/cron_output_raining.log 2>&1

**驗證：**
推估總表的Excel，每天使用dc_pickup.ipynb查詢當天揀次，並連同推估的揀次一同更新在Excel中
→建議：每週五驗證一次即可，如遇連續假期則提前至週四驗證

**異常狀況**
selenium排程抓取當天揀次為0

1. 當預估值為負數時檢查當日揀次資料是否為0，如為0請手動執行該DC的selenium排程，並進入postgresql將該DC當天為0的資料刪除
2. 確認當天揀次均有數值後，手動重新執行chronos2_alldc_raining_0302.py
