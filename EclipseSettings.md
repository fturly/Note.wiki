####修改字符编码
Window &rarr; Preferences &rarr; General &rarr; Workspace 修改Text file encoding  
Window &rarr; Preferences &rarr; General &rarr; Content Types 修改相应类型文件的默认编码方式
####关闭拼写检查
Window &rarr; Preferences &rarr; General &rarr; Editors &rarr; Text Editors &rarr; Spelling 不勾选“Enbale spell checking”
####关闭代码自动校验
Window &rarr; Preferences &rarr; Validation 把build下的所有都取消勾选
####将JRE中的javadoc指向本地文件
####快捷键设置
####代码格式化问题
由于默认的行长度太小,导致格式化时很多断行的发生,以下是解决办法  
在Window &rarr; Preferences &rarr; JavaScript &rarr; Code Style &rarr; Formatter 点击edit>line wraping将"Maximum line width"由80改为400  
在Window &rarr; Preferences &rarr; Web &rarr; HTML Files &rarr; Editor 将Line Width改为400  
在Window &rarr; Preferences &rarr; Java &rarr; Code Style &rarr; Formatter 点击edit>line wraping将"Maximum line width"由80改为400  
在Window &rarr; Preferences &rarr; Java &rarr; Code Style &rarr; Formatter 点击edit>Comments取消勾选"Enable Javadoc comment formatting"
####代码提示和自动补全
在Window &rarr; Preferences &rarr; Java &rarr; Editor &rarr; Content Assist 在"Auto activation triggers for Java"的"."后面添加“abcd...”  
点击“=”，空格和“；”自动上屏的问题：  
更换eclipse插件：org.eclipse.jface.text的jar包
####Link方式安装Eclipse插件
####Maven设置