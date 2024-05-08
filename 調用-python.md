# 調用 python

* 參數如果是 int，要先轉換

```
如果需要传递数字2，只需要输入：${2};
如果时传递数字型变量，那么在定义关键字时，只需定义变量为：${${num}}
```

* 用 evaluate 調用 python list

```
*** Test Cases ***
List Demo

    ${strMessage}    set Variable    ["a70c3199-2452-4331-895f-767c5b89694d","A70C3199-2452-4331-895F-767C5B89694D"]

    Log    strMessage=${strMessage}

    @{arrsyMessage}    evaluate    list(${strMessage})

    Log    target1=${arrsyMessage[0]}
	
    ${retResponse}    Set Variable    ${arrsyMessage}[1]

    Log    target2=${retResponse}

```