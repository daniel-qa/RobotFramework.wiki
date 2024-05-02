# Multiple Browser

使用 webdriver 


* 使用 Alias 切換

```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Test Case 1
    Open Browser    http://www.example.com    Chrome    alias=window1
    [Do Something with window1]
    Switch Browser    window1
    [Do Something else with window1]

Test Case 2
    Open Browser    http://www.example2.com    Firefox    alias=window2
    [Do Something with window2]
    Switch Browser    window2
    [Do Something else with window2]

```

* 使用 Index 切換

```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Test Case 1
    Open Browser    http://www.example.com    Chrome    alias=window1
    [Do Something with window1]
    Switch Browser    window1
    [Do Something else with window1]

Test Case 2
    Open Browser    http://www.example2.com    Firefox    alias=window2
    [Do Something with window2]
    Switch Browser    window2
    [Do Something else with window2]

```