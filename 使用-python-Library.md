# 使用 python Library

python 採用一般 function 寫法，robot framkwork 引入，使用下列方式

* robot 引用

```
*** Settings ***
Library    CustomLibrary.py

*** Test Cases ***
Get FileName Test
    ${full_path} =    Set Variable    /path/to/your/file.txt
    ${file_name} =    Get File Name From Path    ${full_path}
    Log    ${file_name}  # This will output 'file.txt'
```

* python fuction (引用時，函數名稱的底線會變成空白)
```
import os

# 只取檔名
def get_file_name_from_path(full_path):
    return os.path.basename(full_path)
  
# 過濾特定符號，取得前面的檔名
def get_file_name_from_path2(full_path):

	# 取得檔名
	file = os.path.basename(full_path)
	
	result = file
	
	# 篩選檔名
	index = file.find("(")
	
	if index != -1:
		result = file[:index]	

	print(result)  # 輸出 'Princeton'

	return	result
```

* [CustomLibrary.py](https://github.com/daniel-qa/RobotFramework/blob/main/%E4%BD%BF%E7%94%A8%20python%20Library/CustomLibrary.py)

* [demo.robot](https://github.com/daniel-qa/RobotFramework/blob/main/%E4%BD%BF%E7%94%A8%20python%20Library/demo.robot)