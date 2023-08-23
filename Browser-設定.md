## Headless 設定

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