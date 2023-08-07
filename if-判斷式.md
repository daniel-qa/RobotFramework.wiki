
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