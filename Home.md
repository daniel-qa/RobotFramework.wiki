# 主題

## 1 . 操作類別（What you want to do）

### 開啟網頁與導覽

開啟/關閉瀏覽器

切換分頁 / iframe

### 表單操作

填寫輸入框

點選按鈕

上傳檔案

### 選取與檢查

下拉選單選擇

勾選 checkbox / radio

驗證元素是否出現 / 內容正確

### 滑鼠與鍵盤動作

hover、雙擊、拖曳

* [拖曳](https://github.com/daniel-qa/RobotFramework/wiki/%E6%8B%96%E6%9B%B3)

* [點擊](https://github.com/daniel-qa/RobotFramework/wiki/%E9%BB%9E%E6%93%8A)

模擬按鍵輸入



## 2 . 解決問題（Common issues you might face）

* [元素定位不到的形況](https://github.com/daniel-qa/RobotFramework/wiki/%E5%85%83%E7%B4%A0%E5%AE%9A%E4%BD%8D%E4%B8%8D%E5%88%B0%E7%9A%84%E5%BD%A2%E6%B3%81)

等待不到元素怎麼解？

驗證頁面內容常失敗？

如何 debug 測試流程？

如何解析報告？



***

## [SeleniumLibrary](https://github.com/daniel-qa/RobotFramework/wiki/SeleniumLibrary)

***
### 常用指令

```
*** Test Cases ***
根據元素是否存在來執行關鍵字
    Open Browser    https://example.com    chrome
    ${element_exists}=  Run Keyword And Return Status  Element Should Exist  css=.school-menu-tips
    Run Keyword If  ${element_exists}  執行自訂關鍵字
    Capture Page Screenshot     # 截圖
    Close Browser
```
* 頁面不存在 DOM 才執行
```
Page Should Not Contain Element    css=.school-menu-tips
```



***

* [安裝 robot-framework](https://github.com/daniel-qa/RobotFramework/wiki/%E5%AE%89%E8%A3%9D-robot-framework)
> - [Console Debug](https://github.com/daniel-qa/RobotFramework/wiki/Console-Debug)
> - [Robocorp VS Code](https://github.com/daniel-qa/RobotFramework/wiki/VS-IDE-Debug)
> - [bat 呼叫執行檔](https://github.com/daniel-qa/RobotFramework/wiki/bat-%E5%91%BC%E5%8F%AB%E5%9F%B7%E8%A1%8C%E6%AA%94)
* [Headless 設定](https://github.com/daniel-qa/RobotFramework/wiki/Headless-%E8%A8%AD%E5%AE%9A)

* **Classic sample**
```
*** Settings ***
Library    SeleniumLibrary

# Suite Setup       登入
Suite Teardown    關閉Browser

*** Test Cases ***
Open Google and Search
    Open Browser    https://www.google.com    chrome
    # Go To           ${URL}
    # Reload Page                      # 刷新页面 
    # Execute JavaScript    location.reload()
    # Capture Page Screenshot
    Input Text    name=q    自動化測試
    # Clear Element Text    name=q 
    Press Keys    name=q    \n   # \n 對應Enter鍵
    Sleep    3s
    # Go Back         # 回到上一頁
    # Press Keys	   button    RETURN		# Pressing "ENTER" key to element. 
    # ${string1} =    Evaluate    "Hello, " + "World!"    # 使用 + 來組合字串
    ${string} =    Evaluate    ${param1} + ${param2}    # 使用 + 來組合字串
    ${string} =    Evaluate    "xpath=//div[contains(text(),'" + ${param1} + " ')]" 
    Log		${string}
    # Log		${string1}
    # ${string_number} =    Convert To String    ${number}


*** Keywords ***
關閉Browser
    [Documentation]    關閉Browser
    Close Browser
```
