## Get Element



* [Get WebElements](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Get%20WebElements)

```
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Get Multiple Web Elements
    Open Browser    https://www.example.com    chrome
    ${element_list} =    Get WebElements    //a[@class='your-class-name']    # Use XPath or another selector to locate elements

    FOR    ${element}    IN    @{element_list}
        Log    ${element.text}    # Print the text of each element
    END

    Close Browser

```