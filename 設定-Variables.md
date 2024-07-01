https://docs.robotframework.org/docs/variables

## **${EMPTY}**

在Robot Framework中，${EMPTY}是一個特殊的變數，表示一個空的字串或空值。這在設置變數初始值或在需要明確指定空值的情況下很有用

初始化變數：
```
${my_variable}=    Set Variable    ${EMPTY}
```

這個例子將${my_variable}設置為空的字串。

條件設置變數：

```
${result}=    Run Keyword If    condition    Set Variable    ${EMPTY}
```
在這個例子中，${result}會在滿足某個條件時被設置為空的字串。

清空變數值：

```
${my_variable}=    Set Variable    non_empty_value
${my_variable}=    Set Variable    ${EMPTY}
```
這個例子展示了如何使用${EMPTY}來清空${my_variable}的值。

${EMPTY}在Robot Framework中是一個方便的工具，用來管理和處理變數的空值情況，確保代碼的可讀性和一致性。

* 設定 True/Flase

```
${found}=    Set Variable    ${False} 
```

* 變數只在 Test Case 中存在
```
${my_local_var}    Set Variable    Hello World

Log    在 keyword 中設定
Set Test Variable    ${my_test_var}    I'm a test case variable   
```
* 變數只在 keywords 中存在
```
  ${my_keyword_var}    Set Variable    Hello Keyword
```
***

```
Log  檢查學生名單是否有下載

${found}=    Set Variable    ${False}    # 初始化变量 found 为 False

FOR    ${file}    IN    @{files}
	
	#Log    ${file}
	
	Log    條件判斷
	${is_excel}=    Evaluate    '${file}'.endswith('.xlsx')
	${contains_student}=    Evaluate    ('學生名單' in '${file}') or ('学生名单' in '${file}') or ('Student List' in '${file}')
			
	Run Keyword If    ${is_excel} and ${contains_student}    Set Test Variable    ${found}    ${TRUE}    # 如果找到，将 found 设置为 True			
	
END

Run Keyword Unless    ${found}    Fail    No student list Excel file found in directory ${directory}

Log    已下載學生名單
```	
	

***
```
    ${a}    set variable    True
    ${b}    set variable    False
    ${c}    evaluate    ${a} | ${b}
    log    ${c}
    ${d}    evaluate    ${a} & ${b}
    log    ${d}
    ${e}    evaluate    not ${a}
    log    ${e}
```
输出结果为：
```
Starting test: GF-Global UI.L1-案例库-01-布尔运算.booltest
20180802 13:27:53.123 :  INFO : ${a} = True
20180802 13:27:53.124 :  INFO : ${b} = False
20180802 13:27:53.126 :  INFO : ${c} = True
20180802 13:27:53.127 :  INFO : True
20180802 13:27:53.129 :  INFO : ${d} = False
20180802 13:27:53.131 :  INFO : False
20180802 13:27:53.132 :  INFO : ${e} = False
20180802 13:27:53.134 :  INFO : False
Ending test:   GF-Global UI.L1-案例库-01-布尔运算.booltest
```




## Set Variables in Test Cases and Keywords

除了 *** Variables *** section 部分外，還可以在test cases和[keywords](https://docs.robotframework.org/docs/variables#set-variables-in-test-cases-and-keywords)中動態設定變數。變數由關鍵字的回傳值設定。有一些關鍵字明確設定變數值，例如

[Set Variable](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Variable)

[Set Test Variable](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Test%20Variable)

[Set Suite Variable](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Suite%20Variable)

[Set Global Variable](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Global%20Variable)

*** 

[設定變數](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Variable)

[設定測試變數](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Test%20Variable)

[設定套件變數](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Suite%20Variable)

[設定全域變數](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#Set%20Global%20Variable)

它們可用於設定變數的值或更改變數的範圍。

例子：
```
*** Test Cases ***

Test Case 1
    ${my_local_var}    Set Variable    Hello World
    Log    ${my_local_var}    # Pass: Logs the value of the variable
    Set Suite Variable    ${my_suite_var}    I'm a suite variable
    Set Global Variable    ${my_global_var}    I'm a global variable

Test Case 2
    Log    ${my_local_var}    # Fails: Variable only exists in the scope of Test Case 1
    Log    ${my_suite_var}    # Pass: Variable exists for the scope of the whole suite
    Log    ${my_global_var}   # Pass: Variable exists for the scope of the whole test run

Test Case 3
    My Keyword
    Log    ${my_keyword_var}    # Fails: Variable only exists in the scope of My Keyword
    Log    ${my_test_var}    # Pass: Variable  exists in the scope of the test case

*** Keywords ***
My Keyword
    ${my_keyword_var}    Set Variable    Hello Keyword
    Log    ${my_keyword_var}    # Pass: Logs the value of the variable
    Set Test Variable    ${my_test_var}    I'm a test case variable   
```



***

* Sample
```
*** Variables ***
${global_var}  This is a global variable
${index}  1

*** Test Case ***
Example Of Variable
	
	Log    初始化變數
	${sum_result} =  Set Variable    1
	Log To Console    sum_result: ${sum_result}
	
	Log   設定內容值
	${sum_result} =  Set Variable   3	
	Log To Console   sum_result: ${sum_result}    
	
	Log    變數相加
	${result} =  Evaluate  ${index} + 1
	Log To Console    result: ${result} 

	Log To Console    result: ${result} sum_result: ${sum_result}  
	
Example Test Case
	${age} =  Set Variable    30

	# 使用Log关键字将字符串和数字变量一起打印
	Log To Console    Age: ${age}
```

> Log  對於空格很要求，4個或2個空格，都有各自代表的格式含意，要注意

# Variables

## 什麼時候使用$和@和&和% 

變量名稱包括

變量類型標識符（例如$, @, &, %）

大括號{}

變量名稱（例如my_var, my_list, my_dict, my_var2）

變量類型標識符用於定義變量的類型。

```
$ 用於標量變量。
@ 用於列表變量。
& 用於字典變量。
% 用於環境變量。
```

## 設定 Variables

* 在 Test Cases 表中定義變數，宣告變數之後，一定要接 set variable 或 set variable if 關鍵字，然後再接需要設定的值

* 變數間，可以互相賦值

```
https://docs.robotframework.org/docs/variables

在 Robot Framework 常见设置变量内容值的方法：

1. **使用 Variables 部分：**

   在测试套件或测试用例的顶部，你可以**使用 Variables 部分来设置变量**的内容值。

   这些变量将在**整个测试套件或测试用例中可用**。

   ```robotframework
   *** Variables ***
   ${variable_name}     Variable Value
   ```

   在这个例子中，`${variable_name}` 的内容被设置为 "Variable Value"。

2. **使用 Set Variable 关键字：**

   你可以在测试用例中使用 `Set Variable` 关键字来设置变量的内容值。

   ```robotframework
   *** Test Cases ***
   Example Test
       Set Variable    ${variable_name}    New Value
   ```

   这将把 `${variable_name}` 的内容设置为 "New Value"。

3. **使用 Set Suite Variable 或 Set Global Variable 关键字：**

   `Set Suite Variable` 用于设置测试套件范围的变量，而 `Set Global Variable` 则用于**设置全局范围的变量**。

   ```robotframework
   *** Test Cases ***
   Example Test
       Set Suite Variable    ${suite_variable}    Suite Value
       Set Global Variable    ${global_variable}    Global Value
   ```

4. **使用 Set Test Variable 关键字：**

   `Set Test Variable` 关键字用于设置**当前测试用例范围的变量**。

   ```robotframework
   *** Test Cases ***
   Example Test
       Set Test Variable    ${test_variable}    Test Value
   ```

5. **在关键字中创建和设置变量：**

   在自定义关键字中，你可以使用 `Set Variable` 关键字来设置变量的内容值。

   ```robotframework
   *** Keywords ***
   Set Custom Variable
       [Arguments]    ${value}
       Set Variable    ${custom_variable}    ${value}
   ```

   然后在测试用例中调用这个自定义关键字来设置变量的值。

无论使用哪种方法，变量的值都可以是任何有效的字符串、数字或其他数据类型，具体取决于你的需求。