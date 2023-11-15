# bat 呼叫執行檔

* call_sikulix.bat
```
rem java -versions
CALL  D:\\Software\\Sikulix\\call_sikulix.bat

@echo off
echo 延迟5秒...
timeout /t 5 /nobreak > nul
echo 完成延迟。
```
* call_sikulix.bat

> 開啟時，順便設定 JVM，加大，避免記憶體不足，跑不動額外呼叫的程式:例如 Selenium
```
rem java -version
java -Xms3g -Xmx4g -jar D:\\Software\\Sikulix\\sikulixide-2.0.5-win.jar

REM java -jar D:\\Software\\Sikulix\\sikulixide-2.0.5-win.jar
```

***
* JVM 設定說明

```


```
