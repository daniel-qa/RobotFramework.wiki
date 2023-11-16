## SeleniumLibrary
```
SeleniumLibrary is a web testing library for Robot Framework. 
```

### [Locating elements](https://github.com/daniel-qa/RobotFramework/wiki/Timeouts,-waits,-and-delays) [#](https://github.com/daniel-qa/RobotFramework/wiki/Locating-elements) [#](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Locating%20elements)

[Browser and Window](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Browser%20and%20Window)

[Timeouts, waits, and delays](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Timeouts%2C%20waits%2C%20and%20delays)

[Run-on-failure functionality](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Run-on-failure%20functionality)

[Boolean arguments](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Boolean%20arguments)

[EventFiringWebDriver](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#EventFiringWebDriver)

[Thread support](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Thread%20support)

[Plugins](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Plugins)

[Importing](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Importing)

[Keywords](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Keywords)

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
    Input Text    name=q    自動化測試
    Press Keys    name=q    \n   # \n 對應Enter鍵
    Sleep    3s
    # Go Back         # 回到上一頁

*** Keywords ***
關閉Browser
    [Documentation]    關閉Browser
    Close Browser
```
> 通常，表格的每一列的值之間應使用至少兩個空格來區分。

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

> - [使用 python Library](https://github.com/daniel-qa/RobotFramework/blob/main/%E4%BD%BF%E7%94%A8%20python%20Library/CustomLibrary.py)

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

* [Switch Window](https://github.com/daniel-qa/RobotFramework/wiki/Switch-Window)

* [Check Current Browser](https://github.com/daniel-qa/RobotFramework/wiki/Check-Current-Browser)

* [Handle Alert](https://github.com/daniel-qa/RobotFramework/wiki/Handle-Alert)

* [Headless Mode](https://github.com/daniel-qa/RobotFramework/wiki/Headless-Mode)