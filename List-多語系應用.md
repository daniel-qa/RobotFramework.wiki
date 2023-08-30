## List 多語系應用

在 Robot Framework 中使用 List 来实现多语言支持的示例，然后根据用户的语言偏好选择相应的 List 来显示文本内容。

* [multilang_list.robot](https://github.com/daniel-qa/RobotFramework/blob/main/List/multilang_list.robot)

```
*** Settings ***
Library    Collections

*** Variables ***
@{english_texts}    This is an English text.    Click here to continue.    Logout
@{french_texts}     Ceci est un texte en français.    Cliquez ici pour continuer.    Déconnexion

*** Keywords ***
Set Website
    [Arguments]    ${site}
    Run Keyword If    '${site}' == 'rc'		Set Suite Variable    ${qrcode}    123
    Run Keyword If    '${site}' == 'org'	Set Suite Variable    ${qrcode}    456
	
Get Text
    [Arguments]    ${index}
    ${text}    Get From List    ${texts}    ${index}
    [Return]    ${text}
	
	
*** Test Cases ***
Test WebSite String
	Set Website    rc
    Log    qrcode Text: ${qrcode}

	Set Website    org
	Log    qrcode Text: ${qrcode}
```

在 Robot Framework 中使用 List 来实现多语言支持的示例，然后根据用户的语言偏好选择相应的 List 来显示文本内容。

以下是一个包含更長字串的示例：

```
*** Settings ***
Library    Collections

*** Variables ***
@{english_texts}    This is an English text.    Click here to continue.    Logout
@{french_texts}     Ceci est un texte en français.    Cliquez ici pour continuer.    Déconnexion

*** Keywords ***
Set Language
    [Arguments]    ${language}
    Run Keyword If    '${language}' == 'English'    Set Suite Variable    ${texts}    ${english_texts}
    Run Keyword If    '${language}' == 'French'     Set Suite Variable    ${texts}    ${french_texts}

Get Text
    [Arguments]    ${index}
    ${text}    Get From List    ${texts}    ${index}
    [Return]    ${text}
```

* 在测试用例中，你可以这样使用这些关键字来实现多语言支持：
```
*** Test Cases ***
Test English Text
    Set Language    English
    ${text}    Get Text    0
    Log    English Text: ${text}

Test French Text
    Set Language    French
    ${text}    Get Text    0
    Log    French Text: ${text}
```
