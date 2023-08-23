## Headless 設定

* Demo
```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Open Google in Headless Mode
    Open Browser    https://www.google.com    Chrome    options=add_argument("--headless")
    Maximize Browser Window
    Sleep    2s
    Title Should Be    Google
    Close Browser
```

這個範例中的測試案例將在 Chrome 瀏覽器中打開 Google 首頁，並**在 headless 模式下運行**。

**options=add_argument("--headless")** 這一行是用來設置 Chrome 瀏覽器的選項，將其設置為 headless 模式。

我們還使用了 Maximize Browser Window 關鍵字來最大化瀏覽器窗口（即使在 headless 模式下也可以這樣做），

然後使用 Sleep 來等待 2 秒，以確保頁面載入完成。

最後，使用 **Title Should Be** 來驗證頁面的標題是否為 "Google"，然後關閉瀏覽器。

***
* 設定 Chrome 瀏覽器的日誌級別為 1
```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Set Chrome Log Level
    Open Browser    https://www.example.com    Chrome
    Set Browser Log Level    1
    # Your test steps here
    Close Browser
```

****

* Headless 和 windows Size

```
*** Settings ***
Library           SeleniumLibrary

*** Test Cases ***
Set Window Size and Run Headless
    Open Browser    about:blank    headless chrome
    Set Window Size    1200    800
    Go To    https://www.example.com
    # 执行其他测试步骤
    Close Browser
```