# Headless Mode

1. Headless Mode in Robot Framework:

非無界面模式（Headed Mode）： 在這種模式下，測試將以可見的界面運行，您可以觀察到測試在瀏覽器或應用程式中的實際操作。
無界面模式（Headless Mode）： 在這種模式下，測試運行時不會顯示任何視窗或圖形界面。這對於在後台執行測試或在沒有圖形用戶界面的環境中執行測試很有用。

2. Headless Mode in Browser Automation (e.g., Selenium):

非無界面模式： 在這種模式下，瀏覽器將以可見的方式運行，您可以觀察到瀏覽器窗口的動作。
無界面模式： 在這種模式下，瀏覽器在後台運行，並且不顯示實際的瀏覽器視窗。這通常用於自動化測試，以提高效率和避免在測試過程中打斷用戶界面。

**3. 使用Headless的情境：**

自動化測試： 當您希望執行測試時不顯示任何圖形界面，特別是在伺服器上執行時。
CI/CD流水線： 在持續整合/持續部署（CI/CD）流水線中，通常需要在無界面模式下運行測試，以確保測試可以在非交互式的環境中執行。

**效能測試**： 在某些情況下，無界面模式可以**減少系統資源的使用，這對於進行大量效能測試是有利的**。

* 範例

```
*** Settings ***
Library           SeleniumLibrary

*** Test Cases ***
Run Test in Headless Mode
    Open Browser    https://example.com    headlesschrome
    Title Should Be    Example Domain
    Close Browser
```