
* ChromeDriver放置在正确的位置
chromedriver.exe 仅需放到Chrome浏览器安装目录下面。

如: C:\Program Files (x86)\Google\Chrome\Application

或 python 安裝 Path 目錄

* 安裝 robotframework
```
pip install robotframework
```

* sample

```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Open Google and Search
    Open Browser    https://www.google.com    chrome
    Input Text    name=q    自動化測試
    Press Key    name=q    \\13   # \\13 對應Enter鍵
    Sleep    3s
    Close Browser
```
> 通常，表格的每一列的值之間應使用至少兩個空格來區分。

* [登入狀態共用](https://github.com/daniel-qa/RobotFramework/wiki/%E7%99%BB%E5%85%A5%E7%8B%80%E6%85%8B%E5%85%B1%E7%94%A8)

* [CSS Selector](https://github.com/daniel-qa/RobotFramework/wiki/CSS-Selector)

* [Click](https://github.com/daniel-qa/RobotFramework/wiki/Click)

* [導向網頁測試](https://github.com/daniel-qa/RobotFramework/wiki/%E5%B0%8E%E5%90%91%E7%B6%B2%E9%A0%81%E6%B8%AC%E8%A9%A6)