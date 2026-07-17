<!--不区分大小写，建议小写-->
<!-- 属性值使用单引号/双引号都可以 -->
<!-- 语法结构松散 -->

IDEA里输入!(注意是英文格式)然后按tab键，可以一键生成对应的完整结构语言（要先选择语言html）
在html里的注释是<!-- xxx -->;可以选中注释内容，按Ctrl + / 完成注释
（借助AI，完成注释后会给出对应的代码，按tab键）
类似于<h1></h1>里输入开头的尖角号,可以只输入h1按回车即可补全

完成后Ctrl + s 保存，再右键选open in default browser打开默认浏览器，
（目前右键选open with the server 没有反应）
注意如果报错显示打开fail了，把插件版本降回1.1.0版本（在插件页面的卸载下标上选择），最后重启vs code即可。

//（目前右键选open with the server 没有反应）：
    考虑过VS Code 按 Ctrl+, 打开设置；
    搜索 Live Server: Port；
    然后在json
    "liveServer.settings.port": 0
    里把0改成其他除了5500的数字：不写这行 → 默认 5500
                              写 : 0 → 随机端口
                              写 : 5501 → 固定 5501 端口
     发现没用，VS Code右下点击 Go Live 任然瞬间变回 Port:5500。//  
 
 解决右键选open with the server 没有反应的方法：
 卸载 Live Server；
商店搜索 Five Server 安装即可。
