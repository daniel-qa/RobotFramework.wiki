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