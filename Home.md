Welcome to the Candy wiki!
# Candy的4层配置

|  层级   | 位置  |说明|
|  ----  | ----  | ----  |
| 1  | `ini\GeneralSettings.ini` |配置全局内容|
| 2  | ini 目录\子文件夹 |由`ini\GeneralSettings.ini`中`[Candy_Hotkey]` 中对应的**快捷键**进行调用|
| 3  | ini目录\子文件夹\ `[candy].ini` |**快捷键**对应的调用关系，即哪个文件扩展名调用哪个ini配置文件|
|4   | ini目录\子文件夹\ `XXX.ini`|文件扩展名对应的ini配置文件，即最终显示的菜单项|
|4   |ini目录\子文件夹\ `AllExt.ini`  | 扩展名通用选项，可通过`Universal/+  = menu|AllExt` 加到上述`XXX.ini`中|
# `GeneralSettings` 说明
## [General_Settings] 段落

## [TextEditor's_CommandLine] 段落


## [WebBrowser's_CommandLIne] 段落

## [Candy_Hotkey] 段落


## [MyVar] 段落
定义软件的短名称
```
SumatraPDF           = D:\SoftX\SumatraPDF-3.4.6-64\SumatraPDF-3.4.6-64.exe
```





