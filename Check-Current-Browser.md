```
*** Test Cases ***
Check Current Browser
    ${current_title}=  Get Title
    Log  Current Browser Title: ${current_title}
    Should Be Equal  ${current_title}  Example Domain
```
這樣，測試就會輸出當前瀏覽器的標題，你可以根據這個信息確認正在控制的是哪個瀏覽器。