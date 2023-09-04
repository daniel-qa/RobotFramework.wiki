https://www.cnblogs.com/vincy0428/p/15337619.html

# robotframework 中的if语句---- run keyword if 

## 二. 使用示例

### 1. 数字对比

```
*** Variables ***
${num}    5

*** Test Cases ***
Test_001
    log to console    num=${num}
    run keyword if    ${num}>3    log to console    first success
    ...    ELSE    log to console    first fail

    run keyword if    ${num}>${3}    log to console    second success
    ...    ELSE    log to console    second fail

    run keyword if    ${num}<0    log to console    third success
    ...    ELSE IF    ${num}==5    log to console    It's five
    ...    ELSE    log to console    third fail
```
对比数字，直接写数字值**（3）**或变量形式**（${3}）**均可。

* 执行结果：

```
*** Variables ***
${num}    5

*** Test Cases ***
Test_001
    log to console    num=${num}
    run keyword if    ${num}>3    log to console    first success
    ...    ELSE    log to console    first fail

    run keyword if    ${num}>${3}    log to console    second success
    ...    ELSE    log to console    second fail

    run keyword if    ${num}<0    log to console    third success
    ...    ELSE IF    ${num}==5    log to console    It's five
    ...    ELSE    log to console    third fail
```

### 檢查元件是否存在，存在則執行 Keyword

* Ex

```
*** Variables ***
${num}    5

*** Test Cases ***
Test_001
    log to console    num=${num}
    run keyword if    ${num}>3    log to console    first success
    ...    ELSE    log to console    first fail

    run keyword if    ${num}>${3}    log to console    second success
    ...    ELSE    log to console    second fail

    run keyword if    ${num}<0    log to console    third success
    ...    ELSE IF    ${num}==5    log to console    It's five
    ...    ELSE    log to console    third fail
```

* Ex
```
*** Settings ***
Library           SeleniumLibrary

*** Test Cases ***
Check Element and Execute Keyword
    Open Browser    https://example.com    chrome
    ${element_present}    Run Keyword And Return Status    Page Should Contain Element    xpath=//your/xpath
    Run Keyword If    ${element_present}    Your Keyword Here
    Close Browser

*** Keywords ***
Your Keyword Here
    # 在这里执行您想要的操作，例如点击、输入等
```

* 語法

```
Run Keyword If  判斷條件  其他關鍵字  
...    ELSE IF   判斷條件  其他關鍵字   
...     ELSE  判斷條件  其他關鍵字
```

* ex

```
*** Test Cases ***
Example Test
    ${condition}    Set Variable    False
    Run Keyword If    '${condition}' == 'True'    Log    This keyword was True
    ...    ELSE    Log    This keyword was False
    
    Log    End of test
```

* if 執行多行

> 需另外定義 keywork
```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Example Test
    Open Browser    https://www.example.com    chrome
    ${condition}    Set Variable    True
    Run Keyword If    '${condition}' == 'True'    Execute Multiple Steps
    Log    End of test
    Close Browser

*** Keywords ***
Execute Multiple Steps
    [Documentation]    This keyword performs multiple steps if condition is True
    Click Element    id=button_id
    Input Text    id=input_field_id    Hello, Robot Framework
    Submit Form
    Log    Multiple steps were executed
```