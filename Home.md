## [SeleniumLibrary](https://github.com/daniel-qa/RobotFramework/wiki/SeleniumLibrary)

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
> 通常，表格的每一列的值之間應使用至少兩個空格來區分。

* [Chrome Option 設定](https://github.com/daniel-qa/RobotFramework/wiki/Chrome-Option-%E8%A8%AD%E5%AE%9A)

* [CLI 命命參數](https://github.com/daniel-qa/RobotFramework/wiki/CLI-%E5%91%BD%E5%91%BD%E5%8F%83%E6%95%B8) 


* [視窗控制](https://github.com/daniel-qa/RobotFramework/wiki/%E8%A6%96%E7%AA%97%E6%8E%A7%E5%88%B6)

> - [瀏覽器設定](https://github.com/daniel-qa/RobotFramework/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E8%A8%AD%E5%AE%9A)

> - [Switch Window](https://github.com/daniel-qa/RobotFramework/wiki/Switch-Window)

> - [Check Current Browser](https://github.com/daniel-qa/RobotFramework/wiki/Check-Current-Browser)

> - [Scroll Element Into View](https://github.com/daniel-qa/RobotFramework/wiki/Scroll-Element-Into-View)

* [輸入框處理](https://github.com/daniel-qa/RobotFramework/wiki/%E8%BC%B8%E5%85%A5%E6%A1%86%E8%99%95%E7%90%86)

* [字串處理](https://github.com/daniel-qa/RobotFramework/wiki/%E5%AD%97%E4%B8%B2%E8%99%95%E7%90%86)

* [Setup 和 Teardown](https://github.com/daniel-qa/RobotFramework/wiki/Setup-%E5%92%8C-Teardown)

* [登入狀態共用](https://github.com/daniel-qa/RobotFramework/wiki/%E7%99%BB%E5%85%A5%E7%8B%80%E6%85%8B%E5%85%B1%E7%94%A8)

* [CSS Selector](https://github.com/daniel-qa/RobotFramework/wiki/CSS-Selector)

* [Click](https://github.com/daniel-qa/RobotFramework/wiki/Click)

* [導向網頁測試](https://github.com/daniel-qa/RobotFramework/wiki/%E5%B0%8E%E5%90%91%E7%B6%B2%E9%A0%81%E6%B8%AC%E8%A9%A6)

* [驗證網頁元件](https://github.com/daniel-qa/RobotFramework/wiki/%E9%A9%97%E8%AD%89%E7%B6%B2%E9%A0%81%E5%85%83%E4%BB%B6)

* [if 判斷式](https://github.com/daniel-qa/RobotFramework/wiki/if-%E5%88%A4%E6%96%B7%E5%BC%8F)

* [Wait For Condition](https://github.com/daniel-qa/RobotFramework/wiki/Wait-For-Condition)

* [檔案上傳](https://github.com/daniel-qa/RobotFramework/wiki/%E6%AA%94%E6%A1%88%E4%B8%8A%E5%82%B3)

* [執行 javascript](https://github.com/daniel-qa/RobotFramework/wiki/%E5%9F%B7%E8%A1%8C-javascript)

> - [共用函式](https://github.com/daniel-qa/RobotFramework/blob/main/%E5%85%B1%E7%94%A8%E5%87%BD%E5%BC%8F/%E5%85%B1%E7%94%A8%E5%87%BD%E5%BC%8F.robot) 

* [使用 keywords](https://github.com/daniel-qa/RobotFramework/wiki/%E4%BD%BF%E7%94%A8-keywords)

> - [使用 python Library](https://github.com/daniel-qa/RobotFramework/wiki/%E4%BD%BF%E7%94%A8-python-Library)

> - [調用 python ](https://github.com/daniel-qa/RobotFramework/wiki/%E8%AA%BF%E7%94%A8-python)

* [使用 Resource](https://github.com/daniel-qa/RobotFramework/wiki/%E4%BD%BF%E7%94%A8-Resource)

* [取得元件屬性](https://github.com/daniel-qa/RobotFramework/wiki/%E5%8F%96%E5%BE%97%E5%85%83%E4%BB%B6%E5%B1%AC%E6%80%A7)

* [取得相符元件個數](https://github.com/daniel-qa/RobotFramework/wiki/%E5%8F%96%E5%BE%97%E7%9B%B8%E7%AC%A6%E5%85%83%E4%BB%B6%E5%80%8B%E6%95%B8)

* [Template](https://github.com/daniel-qa/RobotFramework/wiki/Template)

* [List 多語系應用](https://github.com/daniel-qa/RobotFramework/wiki/List-%E5%A4%9A%E8%AA%9E%E7%B3%BB%E6%87%89%E7%94%A8)

* [設定 Variables](https://github.com/daniel-qa/RobotFramework/wiki/%E8%A8%AD%E5%AE%9A-Variables)

* [模擬滑鼠操作](https://github.com/daniel-qa/RobotFramework/wiki/%E6%A8%A1%E6%93%AC%E6%BB%91%E9%BC%A0%E6%93%8D%E4%BD%9C)

* [While 迴圈/ For 迴圈](https://github.com/daniel-qa/RobotFramework/wiki/While-%E8%BF%B4%E5%9C%88)

* [Try EXCEPT](https://github.com/daniel-qa/RobotFramework/wiki/Try-EXCEPT)

* [Get Element](https://github.com/daniel-qa/RobotFramework/wiki/Get-Element)


* [Handle Alert](https://github.com/daniel-qa/RobotFramework/wiki/Handle-Alert)

* [Headless Mode](https://github.com/daniel-qa/RobotFramework/wiki/Headless-Mode)

* [Capture Page Screenshot](https://github.com/daniel-qa/RobotFramework/wiki/Capture-Page-Screenshot)

* [Flip-flop](https://github.com/daniel-qa/RobotFramework/wiki/Flip%E2%80%90flop)

* [下拉選單](https://github.com/daniel-qa/RobotFramework/wiki/%E4%B8%8B%E6%8B%89%E9%81%B8%E5%96%AE)

* [檔案處理](https://github.com/daniel-qa/RobotFramework/wiki/%E6%AA%94%E6%A1%88%E8%99%95%E7%90%86)