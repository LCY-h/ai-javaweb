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



<!-- a超链接标签
            href:超链接地址 -url地址
            target:打开方式 
                _blank:在新标签页中打开
                _self:在当前标签页中打开(默认)
                -->



css引入方式：
    行内样式：写在标签的styletongguo1属性中（配合JavaScript使用）
    内部样式：写在stytle标签中（可以写在页面任何位置，但通常约定写在head标签中）
    外部样式：写在一个单独的.css文件中（需要通过link标签在网页中引入）

颜色表示
    /* rgb表示法 */
    /* color: rgb(255, 0, 0); */

    /* RGBA表示法 （透明度）*/
    /* color:  rgba(255, 0, 0, 0.5); */

    /* 十六进制表示法 */
    /* color: #ff0000; */



/* 元素选择器 */(优先级最后)
        /* span {
            color:grey;
        } */
 /* 类选择器 */
        /* .cls {
            color: #f00;
        } */

 /* ID选择器 */ (优先级最高)
        #time {
            color: grey;
        }



alt+p联网使用ai
<!-- 定义一个视频，引入video/news.mp4 -->
     <!-- video标签属性
            src: 视频文件的路径
            controls: 显示播放控件
            autoplay: 自动播放
            loop: 循环播放
            width: 视频宽度（建议:宽度和高度只设置一个即可，另一个会根据比例自动调整）
                单位：
                px: 像素
                %: 百分比（相对于父元素的百分比）
            height: 视频高度
     -->

<!-- 定义一张图片，引入img/1.gif -->
     <!-- img标签属性
        src: 图片文件的路径
            1. 相对路径：
                1.1相对当前文件路径："img/1.gif"
                1.2相对当前文件上级目录路径："../img/1.gif"
            2. 绝对路径
                2.1绝对磁盘路径："D:\Users\LCY\Desktop\spring ai学习\ai+javaweb\HTML-CSS\img\1.gif"（不推荐）
                2.2绝对网络路径：http://www.cctv.com/img/1.gif
        alt: 图片无法显示时的替代文本
        width: 图片宽度（建议:宽度和高度只设置一个即可，另一个会根据比例自动调整）
            单位：
            px: 像素
            %: 百分比（相对于父元素的百分比）
        height: 图片高度 -->




 <!-- 加粗文本的两种方式： -->
        <!-- <b>央视网消息</b> -->
        <!-- <strong>&nbsp;&nbsp;&nbsp;&nbsp;央视网消息</strong> -->
         <!-- <strong>具有强调意义 -->
         <!-- &nbsp; 空格符号，HTML中空格符号不生效，需要使用&nbsp; -->

        <!-- &lt; 小于号符号<，HTML中小于号符号不生效，需要使用&lt; -->
        <!-- &gt; 大于号符号>，HTML中大于号符号不生效，需要使用&gt; -->

<!-- <u></u>和<ins></ins>下划线，<ins></ins>具有强调语义 -->
<!-- <i></i>和<em></em>倾斜，<em></em>具有强调语义 -->
<!-- <s></s>和<del></del>删除线，<del></del>具有强调语义 --> 

p {
           /* 设置行高 */
           line-height: 2;/*行高：2倍行高*/
           /* 设置首行缩进 */
            text-indent: 2em;/*首行缩进：2个字符*/
        }




按F12打开网页开发工具/或右键选择检查
 /* 盒子模型 */
        /* 内容区域（content）,
        边框区域（border）,
        内边距区域（padding）,
        外边距区域（margin） */

        /* <div>标签:
            一行只显示一个<div>标签，独占一行；
            默认宽度是父元素的100%，高度由内容撑开；
            可以设置<div>标签的宽度、高度。
        </div> */
        /* div {
            width: 100%;/*(默认是content的100%)
            height: auto;
            background-color: #f9f9f9;
            padding: 10px 20px 20px 20px;/*四个参数：分别对应上右下左
            border: 1px solid #ccc;/*一个参数：上下左右实线#ccc
            margin: 10px 0;/*两个参数：上下边距为10px，左右边距为0
        } */
        

        /* <span>标签:
            一行可以显示多个<span>标签，不独占一行；
            默认宽度是内容的宽度，高度由内容撑开；
            可以设置<span>标签的宽度、高度。
        </span>*/





/* 顶部导航栏样式 */
        .header {
            background-color: #9d9797;
            display: flex;/*设置为flex布局,为元素之间提供空间分布和对齐方式*/
            justify-content: space-between;/*设置为水平方向上的空间分布，左右对齐*/
            padding: 10px;/*设置左右内边距为10px，上下内边距为10px*/
            align-items: center;/*设置为垂直方向上的居中对齐*/
        }

        /*
        display:
                 flex;/*设置为flex布局，弹性布局
        justify-content: /*子元素在主轴方向上的对齐方式
                space-between;/*先两边贴边，再平均分布
                space-around;/*设置为水平方向上的空间分布，平均分布
                flex-start;/*设置为水平方向上的空间分布，左对齐
                flex-end;/*设置为水平方向上的空间分布，右对齐
                center;/*设置为水平方向上的居中对齐
        flex-direction: /*设置为主轴
                row;/*设置为水平方向上的布局
                column;/*设置为垂直方向上的布局
        flex-wrap: nowrap;/*设置为不换行*/
        */
        /* 如果只需要设置某一个方向的边距，可以使用单个参数来设置，如：
        margin-top: 10px;/*设置上边距为10px
        margin-bottom: 10px;/*设置下边距为10px
        margin-left: 10px;/*设置左边距为10px
          margin-right: 10px;设置右边距为10px */


表单项
在浏览器中F12打开网页开发端（注意一定要在点提交前打开F12），找到“网络”点击，里面的“save”(原先代码写的<form action="/save" method="post">)，点击后，可以再点击“负载”，点击里面的“查看源”即可
      
 <!-- form表单标签：
        action属性：指定表单数据提交的URL
        method属性：指定表单数据提交的方法
            get:默认，表单数据作为查询参数附加在URL后面，如：/save?name=tom&age=18
                特点：
                1.数据量小，适合提交简单的数据
                2.如果表单中包含了隐私数据，如密码、信用卡号等，不适合使用get方法提交
            post：表单数据包含在消息体/请求体中提交到服务器
                特点：
                1. 安全
                2. 请求大小没有限制
        注意事项：表单项的name属性不能为空，否则提交时会丢失数据

        submit按钮：提交表单数据
        reset按钮：重置表单数据
        submit按钮：提交表单数据
        reset按钮：重置表单数据
    -->



    <!-- value表单项提交的值----->
    <!-- <input>的type属性：
                        text:文本框
                        password:密码框
                        radio:单选框
                        checkbox:复选框
                        file:文件上传
                        date:日期选择
                        time:时间选择
                        datetime-local:日期时间选择
                        button:按钮
                        submit:提交按钮
                        reset:重置按钮
        <select>定义下拉选择框<option>选项
        <textarea>定义多行文本输入框,文本域
        -->
 <!--<label>提高用户体验-->
