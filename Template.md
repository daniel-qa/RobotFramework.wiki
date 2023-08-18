## Template

https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#test-templates



* Ex
```
*** Test Cases ***
My Test
    [Template]    Search Article Template
    ${articleName1}
    ${articleName2}
```

```
*** Keywords ***
Search Article Template
    [Documentation]    Tempalte for search ithelp aritcle need give aritcle variable
    [Arguments]    ${article}
    Click Search Button
    Input Search Content    ${article}
    Click Article Checkbox
    Click Submit Button
    Verify Article Is Existing    ${article}
```