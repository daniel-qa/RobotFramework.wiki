### 资源文件

资源文件应该只包含**关键字和变量**，而不应该包含测试用例或任务。

这是因为资源文件的主要目的是存储可重用的关键字，以便在不同的测试套件中引用和调用。

* Resource 文件範本
> 登入_Resource.robot
```
*** Settings ***
Documentation     登入
Library           SeleniumLibrary

*** Variables ***
${LOGIN_URL}      https://url.net
${USERNAME}       guest
${PASSWORD}       guest

*** Keywords ***
登入
    [Documentation]    執行登入動作
    Open Browser    ${LOGIN_URL}    chrome
    Maximize Browser Window
    Sleep    5s
    Click Element     xpath=//img[contains(@src,'/img/icon_teacher')]
    Input Text        id=tmdID    ${USERNAME}
    Input Password    id=tmdpw    ${PASSWORD}
    Click Element     xpath=//div[@id='login']/div[3]/div/div[2]/form/div[2]/div/div/span/i
    #Element Should Be Visible    xpath=//div[contains(text(),'Welcome')]

demotest
    [Documentation]    Resource Test
    Log    Resource test
```
* 呼叫 Resource 文件
> main.robot
```
*** Settings ***
Resource    登入_Resource.robot

*** Test Cases ***
Example Test
	demotest
	登入
```


**${CURDIR}** 是Robot Framework内置的变量，用于表示当前目录。

```
*** Settings ***
Resource    ${CURDIR}\\ExternalKeywords.robot
#D:\\Code\\IES5_Autotest\\robot_framework\\ExternalKeywords.robot
```


* Ex
```
*** Variables ***
${CURRENT_DIRECTORY}  ${CURDIR}

*** Keywords ***
Print Current Directory
    Log  Current directory: ${CURRENT_DIRECTORY}
```

* 使用 Resource
```
*** Settings ***
Resource  my_resource.robot

*** Test Cases ***
Example Test
    Print Current Directory
```

