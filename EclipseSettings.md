####修改字符编码
Window &rarr; Preferences &rarr; General &rarr; Workspace 修改Text file encoding  
Window &rarr; Preferences &rarr; General &rarr; Content Types 修改相应类型文件的默认编码方式
####关闭拼写检查
Window &rarr; Preferences &rarr; General &rarr; Editors &rarr; Text Editors &rarr; Spelling 不勾选“Enbale spell checking”
####关闭代码自动校验
Window &rarr; Preferences &rarr; Validation 把build下的所有都取消勾选
####将JRE中的javadoc指向本地文件
####快捷键设置
1.  undo：默认Ctrl+Z，Redo：默认shift+Alt+z,修改为Ctrl+Z

####代码格式化问题
硬件条件：1440*900；Eclipse字体设置12；  
行长度太小，会导致很多的断行；行长度太大，导致需要滚动来看清一行；  
解决方案：  
（1）对于忽略换行和空格的XML文件：  
在Window &rarr; Preferences &rarr; Web &rarr; HTML Files &rarr; Editor 将Line Width改为200  
Inline Element:
将a，input，label，li，select 去掉（remove） 
在Window &rarr; Preferences &rarr; XML &rarr; XML Files &rarr; Editor 将Line Width改为200  
（2）对于可以手动换行的文件（js，java）  
在Window &rarr; Preferences &rarr; JavaScript &rarr; Code Style &rarr; Formatter 点击edit>line wraping将"Maximum line width"由80改为400  
在Window &rarr; Preferences &rarr; Java &rarr; Code Style &rarr; Formatter 点击edit>line wraping将"Maximum line width"由80改为400  
在Window &rarr; Preferences &rarr; Java &rarr; Code Style &rarr; Formatter 点击edit>Comments取消勾选"Enable Javadoc comment formatting"
####代码提示和自动补全
在Window &rarr; Preferences &rarr; Java &rarr; Editor &rarr; Content Assist 在"Auto activation triggers for Java"的"."后面添加“abcd...”  
点击“=”，空格和“；”自动上屏的问题：  
在eclipse\plugins\目录下，替换org.eclipse.jface.text_3.9.2.v20141003-1326.jar

[eclipse 中设置 Java/JSP/JS/HTML/CSS 智能提示](http://www.cnblogs.com/MichaelLu/archive/2012/10/14/2723400.html)
####Link方式安装Eclipse插件
（1）在Eclipse的安装目录下新建两个文件夹：一个用来存放插件，取名为myplugins；另一个用来存放link文件，取名为links。  
（2）将下载的插件解压缩到myplugins目录下，解压路径为 Eclipse安装路径/myplugins/插件名。由于Eclipse会到指定的目录下查找eclipse/features目录和eclipse/plugins目录，以寻找合法的Eclipse插件，这就要求目标目录必须包含一个/eclipse目录 。如果解压的文件夹没有/eclipse目录，可以在解压目录下新建一个 /eclipse目录 ，然后把 plugins和features目录转移到刚建立的/eclipse目录中 。  
（3）在Links目录中建立一个link文件，可以取名为 插件名.link。在文件中添加如下内容 “path=插件解压路径”，保存文件。
（4）启动Eclipse即可以看到安装的插件。如果安装后看不到插件，（则需要把Eclipse目录下的configuration目录删除），重新启动Eclipse。
对于使用Links方式安装Eclipse插件，做如下几点补充说明：  
（1）插件可以分别安装到多个自定义的目录中，一个自定义目录中可以安装多个插件。  
（2）Link文件的文件名及扩展名可以任意取（使用.txt、.link都无关紧要），只要保证link文件中path路径使用“//”分隔 。  
（3）Links目录也可以有多个link文件 ，每个link文件中的path参数都将生效；一个link文件中可以有多个path参数。  
（4）插件可以使用相对路径。如果插件目录建立在Eclipse安装目录下，path参数后的路径可以简写为“path=myplugins/插件解压文件夹” 。  
####Maven设置
在Window &rarr; Preferences &rarr; Maven &rarr; 选中"Download Artifact Sources"和"Download Artifact JavaDoc" 
####Eclipse的JS验证报错问题
右键项目 -> properties -> Builders 去掉JavaScript Validator 前面的勾  
或者  
修改项目目录下的.project文件，删除：
```
<buildCommand>
    <name>org.eclipse.wst.jsdt.core.javascriptValidator</name>
    <arguments></arguments>
</buildCommand>
和
<nature>org.eclipse.wst.jsdt.core.jsNature</nature>
```

####Eclipse自动提示功能挂掉的解决办法
http://blog.csdn.net/xuqingfeng77/article/details/7847352  
