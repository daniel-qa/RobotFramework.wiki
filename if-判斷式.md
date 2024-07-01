https://www.cnblogs.com/vincy0428/p/15337619.html

## Run Keyword If

*  依 True/False 設定變數
```
    Run Keyword If    '${contains_net}' == 'True'    Set Variable    ${new_variable}    Hello, World!
    Log    ${new_variable}
```


### keyword 的用法，等同於 python 的 function，也可接參數

```
*** Settings ***
Library           SeleniumLibrary

*** Test Cases ***
Check Element and Execute Keyword
    Open Browser    https://example.com    chrome
    ${element_present}    Page Should Contain Element    xpath=//a[contains(@href,'example')]
    Run Keyword If    ${element_present}    Click Link    xpath=//a[@href,'example')]
    Close Browser

*** Keywords ***
Click Link
    [Arguments]    ${locator}
    Click Element    ${locator}
```


### if else 範例

* run keyword if 多个执行语句使用：

注意点：关键字连接的 “and” 使用小写，使用大写就会包语法错误：

SyntaxError: invalid syntax (<string>, line 1)
```
*** Test Cases ***
demo case
    Run Keyword If  ${True}   run keywords    log    yes    AND    log    NO
```
* else Demo
```
  ${variable}    Set Variable  None
  Run Keyword If  "${variable}"=="None"    Keyword1    ELSE    Keyword2
```
* True, False 的表達示
```
${True}  ${False}
'True'   'False'
```
* 設定 True, False
```
${element_present} =  Set Variable    False
Log    Value of my_variable is: ${element_present}
```

# robotframework 中的if语句---- run keyword if 

## 二. 使用示例

### 1. 数字对比

```
*** Variables ***
${num}    5

*** Test Cases ***
Test
    log to console    num=${num}
    run keyword if    ${num}>3    log to console    first success
    ...    ELSE    log to console    first fail

    run keyword if    ${num}>${3}    log to console    second success
    ...    ELSE    log to console    second fail

    run keyword if    ${num}<0    log to console    third success
    ...    ELSE IF    ${num}==5    log to console    It's five
    ...    ELSE    log to console    third fail
```
对比数字，直接写数字值（3）或变量形式（${3}）均可。

* 执行结果：

```
Test_001                                                              num=5
.first success
.second success
.It's five
Test_001                                                              | PASS |
```

### 2. 字符串对比

在自动化中，经常会比较获取到的页面的值和预期值是否相同。

若变量为字符串，则变量和被比较值都要加单引号‘’或双引号“”。

```
*** Variables ***
${str2}    abc
*** Test Cases ***
Test_001
    log to console    str=${str2}

    run keyword if    '${str2}'=='abc'   log to console    success
    ...    ELSE    log to console    fail
```

* 执行结果：

```
Test_001                                                              str=abc
.success
Test_001                                                              | PASS |
```

* 檢查字串包含子字串

```
run keyword if    'a' in 'abc'   log to console    success
```

### 檢查元件是否存在，存在則執行 Keyword

* **Run Keyword And Return Status**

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