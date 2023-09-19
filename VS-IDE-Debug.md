https://robocorp.com/docs/developer-tools/visual-studio-code


* 1. **Install Robocorp Code Extension** 

  https://marketplace.visualstudio.com/items?itemName=robocorp.robocorp-code

  會一併安裝 **Robot Framework Language Server extension**

  Install this extension together with the [Robot Framework Language Server extension](https://marketplace.visualstudio.com/items?itemName=robocorp.robotframework-lsp).

使用教學影片:

https://www.youtube.com/watch?v=0F0WvuLuVuM&list=PLfXJKwwF049DIZxvwYuBgahHcDDGPpfN6&index=2&ab_channel=Robocorp

在 vscode 最上方的命令列，輸入下列字串，會產生提示字串
```
>robocorp
```

```
>Robocorp Create Robot
```

* 2. 

***

### VS IDE Debug

是的，Robot Framework 可以在 Visual Studio Code (VSCode) 中进行调试。

要在 VSCode 中进行 Robot Framework 的调试，你可以遵循以下步骤：

安装 Robot Framework 插件： 打开 VSCode，进入扩展（Extensions）市场, 

一些常用的插件包括 "Robot Framework Language Server" 和 "Robot Framework Intellisense"。

* 1. 创建 Robot Framework 项目： 

在 VSCode 中，创建一个新的文件夹，用于存放你的 Robot Framework 测试项目。

在该文件夹中，创建一个 .robot 扩展名的文件，这将是你的测试套件文件




* 2. 编写测试代码： 在 .robot 文件中编写你的测试用例和关键字。你可以利用插件的自动补全功能来简化代码编写过程。

**Hello World.robot**
```
*** Test Cases ***
Hello, World!
    Log    Hello, World!
```

* 3. 配置调试器： 在项目文件夹中创建一个 **.vscode**文件夹（如果不存在），并在其中创建一个 **launch.json**文件。在 launch.json 文件中配置调试器设置。以下是一个示例的配置：

json

https://forum.robotframework.org/t/configuration-of-vscode-launch-json/3924/23?page=2

```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Robot Framework Debug",
            "type": "robotframework-lsp",
            "request": "launch",
            "args": [],
            "cwd": "${workspaceFolder}",
            "program": "${workspaceFolder}/path/to/your/tests.robot",
            "console": "integratedTerminal"
        }
    ]
}
```
确保将 program 替换为你的测试套件文件的路径。

* 4. 开始调试： 在 VSCode 中，打开你的测试套件文件（.robot 文件）。

 然后点击 VSCode 左侧的调试图标，选择你刚刚配置的调试配置（"Robot Framework Debug"），并点击绿色的“开始调试”按钮。这将启动调试会话并执行你的测试用例。

* 5. 查看调试输出： 调试会话启动后，你可以在 VSCode 底部的调试控制台中查看测试执行的输出，包括日志、断言状态等信息。

请注意，上述步骤的具体细节可能会因为插件版本、配置变化等而有所不同。建议你查阅插件的文档以获取最新的详细指导。

总之，通过适当的插件和配置，你可以在 Visual Studio Code 中很方便地进行 Robot Framework 的调试工作。