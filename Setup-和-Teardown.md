# Setup 和 Teardown

* 使用 **Suite Setup** 來指定整個 **test suite 只執行一次的設定**

 這是一個在suite開始執行之前執行的關鍵字。你只需要在suite的開頭加上這樣的設定：
 
( Suit Teardown 也相同)

```
*** Settings ***
Suite Setup    Your Setup Keyword Here

*** Test Cases ***
Your Test Case 1
    # Test steps go here

Your Test Case 2
    # Test steps go here

# More test cases...

```


* [创建测试用例](https://robotframework-userguide-cn.readthedocs.io/zh-cn/latest/CreatingTestData/CreatingTestCases.html#test-case-syntax)

* [套件的Setup和Teardown](https://robotframework-userguide-cn.readthedocs.io/zh-cn/latest/CreatingTestData/CreatingTestSuites.html#setupteardown)

测试套件和 [测试用例一样](https://robotframework-userguide-cn.readthedocs.io/zh-cn/latest/CreatingTestData/CreatingTestCases.html#test-setup-and-teardown) 可以设置Setup和Teardown. 测试套件的Setup在其中所有测试用例和子套件运行之前被执行, Teardown则是在之后执行.


**RobotFramework 之 Setup和Teardown**

https://blog.csdn.net/qq_44614026/article/details/115314438