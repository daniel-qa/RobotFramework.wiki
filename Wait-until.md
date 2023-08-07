https://ithelp.ithome.com.tw/articles/10296531?sc=iThelpR

* Wait Until Element Is Visible  

```
Wait Until Element Is Visible  xpath=//div[@class="a4bIc"]/input
```



```
*** Settings ***
Library  SeleniumLibrary  implicit_wait=20.0

*** Test Cases ***
Testing implicit wait
    Open browser  http://www.google.com  chrome
    Wait until page does not contain element  //iDontExist
```