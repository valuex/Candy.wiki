切换到aAHK V2， 不再更新
# 创建Cando 文件
1. 文件名： 任意，此处定义为`CandoAHKScript.ahk`
2. 文件格式： UTF-8
3. 文件内容： `Cando_LabelName:`, 注意`Cando_` 首字母要大写，示例：
``` autohotkey
Cando_SmartUnzip:
	SmartUnzip_MultiFileIndicator:=0
	SmartUnzip_HasFolderIndicator:=0
	SmartUnzip_Level1FolderName:=
	SmartUnzip_FolderNameA:=
	SmartUnzip_FolderNameB:=
```

# Cando 文件的引用
1. 在`candy.ahk` 的文件末尾添加`#Include %A_ScriptDir%\Cando\CandoAHKScript.ahk`进行关联
2. 在对应的`XXX.ini`文件中加上 `MenuName= cando|LabelName` ，注意，此处`LabelName`需要与Cando 文件中的保持一致,如下图`①②`所示

![image](https://github.com/valuex/Candy/assets/3627812/a1aefb08-048e-421c-a471-d82b4317bb0b)


