## Get Element



* [Get WebElements](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Get%20WebElements)

```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Get Multiple Web Elements
    Open Browser    https://www.example.com    chrome

    ${elements} =    Get WebElements    //a[@class='your-class-name']    # Selector to locate elements

    FOR    ${element}    IN    @{elements}
        Log    ${element.text}    # Print the text of each element
    END

    Close Browser

```

* 取得元素個數
```
  ${count} =	Get Element Count	name:div_name
  Should Be True	${count} > 2	
```

* List 指定特定元素

```
Click Element    @{elements}[2]    # 使用索引 [2] 選擇第三個元素
```

```
Input Text  ${elements}[1]  ${PIN}
```