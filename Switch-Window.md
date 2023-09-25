### Switch Window

```
*** Settings ***
Library           SeleniumLibrary

*** Variables ***
${URL}            http://example.com

*** Test Cases ***
Switch Windows Example
    Open Browser    ${URL}    Chrome
    Maximize Browser Window
    Click Element    //a[@target='_blank']    # 假設這個鏈接會打開一個新的窗口
    Switch Window    index=1    # 切換到新窗口，index=0代表原始窗口
    # 在新窗口中執行操作
    Title Should Be    New Window Title    # 你可以確保新窗口的標題是正確的
    Switch Window    index=0    # 切換回原始窗口
    # 在原始窗口中執行操作
    Title Should Be    Original Window Title

    # 最後關閉瀏覽器
    Close Browser
```
* 取得 Window Title
```
    ${titles} =    Get Window Titles
    Log    Window Titles: ${titles}
```