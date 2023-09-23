
###  VS New Project

https://qaautomation.expert/category/robot-framework/




### log to console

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