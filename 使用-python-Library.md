# 使用 python Library

python 採用一般 function 寫法，robot framkwork 引入，使用下列方式
```
*** Settings ***
Library    CustomLibrary.py

*** Test Cases ***
Get FileName Test
    ${full_path} =    Set Variable    /path/to/your/file.txt
    ${file_name} =    Get File Name From Path    ${full_path}
    Log    ${file_name}  # This will output 'file.txt'
```

* [CustomLibrary.py](https://github.com/daniel-qa/RobotFramework/blob/main/%E4%BD%BF%E7%94%A8%20python%20Library/CustomLibrary.py)

* [demo.robot](https://github.com/daniel-qa/RobotFramework/blob/main/%E4%BD%BF%E7%94%A8%20python%20Library/demo.robot)