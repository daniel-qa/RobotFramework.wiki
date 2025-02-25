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
