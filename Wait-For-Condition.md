https://ithelp.ithome.com.tw/articles/10296531?sc=iThelpR


* **Wait Until    Element Is Clickable**
```
    ${element} =  Wait Until Element Is Clickable  //button[@id='myButton']    
```
* **Wait Until    Element Is Visible**  

```
Wait Until   Element Is Visible  xpath=//div[@class="a4bIc"]/input
```

* **Wait Until    Page Contains Element**
```
Wait until Page Contains Element  xpath://div[@id="header"]//span[contains(text(), "text")]  
```

* 使用 Keywords 和 Template

```
*** Settings ***
Library    Selenium2Library

Suite Setup  Open Browser  https://google.com  chrome
Suite Teardown  Close Browser

*** Variables ***
${userName1}  小明
${userName2}  小美
${userName3}  小華

*** Test Cases ***

Search Name And Verify Data 
  [Template]  Seach Repeat  
  ${userName1}
  ${userName2}
  ${userName3}

*** Keywords ***
Search Submit
  [Arguments]    ${name}
  Wait Until Element Is Visible  xpath=//div[@class="a4bIc"]/input
  Input Text  xpath=//div[@class="a4bIc"]/input  ${name}
  submit form

Back Google Index
  Wait Until Element Is Visible  id=logo
  Click Link  id=logo

Search Verify
  [Arguments]    ${name}
  Wait Until Element Is Visible  xpath=//div[@class="yuRUbf"]/a/h3
  Element Should Contain  xpath=//div[@class="yuRUbf"]/a/h3  ${name}
  Get Element Attribute  xpath=//div[@class="yuRUbf"]/a  href

Seach Repeat
  [Arguments]    ${name}
  Search Submit  ${name}
  Search Verify  ${name}
  Back Google Index

```


***
```
*** Settings ***
Library  SeleniumLibrary  implicit_wait=20.0

*** Test Cases ***
Testing implicit wait
    Open browser  http://www.google.com  chrome
    Wait until page does not contain element  //iDontExist
```