# 調用 python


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