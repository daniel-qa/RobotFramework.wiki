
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