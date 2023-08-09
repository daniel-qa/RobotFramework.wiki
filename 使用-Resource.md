
**${CURDIR}** 是Robot Framework内置的变量，用于表示当前目录。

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

