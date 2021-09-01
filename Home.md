# AV-Magnet-Catcher Wiki

## 目錄
 - [快速開始](#quickStart)
 - [Config配置](#config)
    - [Uncensored](#config_u)
<!--    - [Setting](#config_s) -->

    

<!--    - [Cookies](#config_c) -->
 - [模組安裝](#Dependences)

<h2 id="quickStart">快速開始</h2>

1. 可下載[正式發行版本](https://github.com/dec880126/AV-Magnet-Catcher/releases)，或Source Code運行(開發者)
2. 配置config.ini，詳細內容請參照以下教學
3. 依照程式內之導覽運行即可

<h2 id="config">Config 配置</h2>

<!--<h3 id="config_s">Setting</h3>

 - Synology
 > 是否要開啟**Synology Web API**，自動上傳 BT 任務到你的Synology NAS

 - MultiThreading
 > 是否要開啟多線程處理，預設為開啟-->

<h3 id="config_u">Uncensored</h3>

 - exclude
 > 可選擇填入爬取文章時想要排除的關鍵字<br>
 > 若有多個關鍵字，每個關鍵字之間請以 `,` 作為間隔

<!--<h3 id="config_c">Cookies</h3>

 - t66y
 > 填入你的草榴社區之Cookie

 - FileSave2009
 > 此為草榴社區的bt下載連結網站的cookie-->

<h2 id = "Dependences">模組安裝</h2>
如果要運行source code版本，運行請先安裝Python 環境以及安裝以下模組
請於終端機(CMD, Powershell, Terminal) 中輸入以下指令來安裝模組

> 終端機開啟方法: <br>Windows用戶: 輸入`開始+X`來尋找<br>MacOS用戶: 可透過`Command + 空白鍵`並輸入`Terminal`來尋找

`pip install bs4 Datetime alive-progress`