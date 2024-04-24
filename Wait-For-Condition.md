
# 如何在 Robot Framework 中處理等待（隱式和顯式） [#](https://www.neovasolutions.com/2022/08/12/how-to-handle-waits-implicit-and-explicit/)

## 設定隱式等待時間

* 取得目前的隱式等待設定值

```
*** Settings ***
Library    SeleniumLibrary 
*** Variables ***
${browser}  chrome
${url}  https://opensource-demo.orangehrmlive.com/
*** Test Cases ***
ImplicitWait Test
    ${implicit_wait}=   get selenium implicit wait      #will give default implicit wait that is set
    log to console    ${implicit_wait}      #will print the default implicit wait

    set selenium implicit wait    10 seconds     #will set a new implicit wait time
    open browser    ${url}  ${browser}
    maximize browser window
    input text    xpath://input[@id="txtUsername"]  Admin
    input text    xpath://input[@id="txtPassword"]  admin123
    click element    xpath://input[@id="btnLogin"]

ExplicitWait Test
    go to        https://demo.anhtester.com/
    maximize browser window
    wait until page does not contain    OrangeHRM
    wait until page contains    Selenium Easy - Best Demo website to practice Selenium 
```
p.s 如果有兩個引入 SeleniumLibrary，則先讀取第一個設定值，implicit_wait = 5秒

```
Library  SeleniumLibrary  implicit_wait=5.0
Library  SeleniumLibrary 
```
## 設定顯示等待

Explicit Wait: 


```
# 等待下一题按钮出现，等待时间为10秒
Wait Until Element Is Visible    css=.pageCtl2 button:nth-child(2)    timeout=10s

# 判断下一题按钮是否启用
${next_button_enabled}    Run Keyword And Return Status    Element Should Be Enabled    css=.pageCtl2 button:nth-child(2)

# 如果按钮启用，输出日志
Run Keyword If    '${next_button_enabled}' == 'True'    Log    下一题按钮已启用

# 如果按钮未启用，输出日志
Run Keyword If    '${next_button_enabled}' == 'False'    Log    下一题按钮未启用
```



***

## 設定隱式等待時間

這將設置隱式等待時間為20秒。這樣一來，在使用SeleniumLibrary的任何關鍵字時，如果元素沒有立即被找到，Selenium將等待最多20秒。

```
*** Settings ***
Library  SeleniumLibrary  implicit_wait=20.0

*** Test Cases ***
Testing implicit wait
    Open browser  http://www.google.com  chrome
    Wait until page does not contain element  //iDontExist
```
***


https://ithelp.ithome.com.tw/articles/10296531?sc=iThelpR

* [**Set Selenium Implicit Wait**](https://github.com/daniel-qa/RobotFramework/wiki/Set-Selenium-Implicit-Wait)

* [**Wait Until Element Is Enabled**](https://github.com/daniel-qa/RobotFramework/wiki/Wait-Until-Element-Is-Enabled)

>  一等元件等待，用 Is Enabled


* [**Wait Until Element Is Visible**](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Wait%20Until%20Element%20Is%20Visible)

   會等待直到指定的元素可見或達到可見狀態，**等待的時間不是事先固定的，而是由你設定的 timeout 決定**。

   **當元素可見時或達到可見狀態時，或者超過指定的時間（timeout）後，它將繼續執行下一個步驟**。

```
*** Test Cases ***
Example Test
    Open Browser  https://example.com  chrome
    Wait Until Element Is Visible    xpath://div[@id='exampleDiv']  timeout=10s
    Wait Until Element Is Visible    id=tmdID    10s
```
* **Wait Until Element Is Clickable**

```
    ${element} =  Wait Until Element Is Clickable  //button[@id='myButton']
```
* **Wait Until Element Is Visible**  

```
Wait Until Element Is Visible  xpath=//div[@class="a4bIc"]/input
```

* **Wait Until Page Contains Element**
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




