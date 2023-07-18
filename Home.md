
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
