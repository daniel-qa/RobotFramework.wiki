### 资源文件

资源文件应该只包含**关键字和变量**，而不应该包含测试用例或任务。

这是因为资源文件的主要目的是存储可重用的关键字，以便在不同的测试套件中引用和调用。


**${CURDIR}** 是Robot Framework内置的变量，用于表示当前目录。

```
*** Settings ***
Resource    ${CURDIR}\\ExternalKeywords.robot
#D:\\Code\\IES5_Autotest\\robot_framework\\ExternalKeywords.robot
```


* Ex
```
*** Variables ***
${CURRENT_DIRECTORY}  ${CURDIR}

*** Keywords ***
Print Current Directory
    Log  Current directory: ${CURRENT_DIRECTORY}
```

* 使用 Resource
```
*** Settings ***
Resource  my_resource.robot

*** Test Cases ***
Example Test
    Print Current Directory
```

