# 概述
EarthWorm AutoTesting 自动化测试框架是Issac同学在Dagger、Java ScriptEngine、Java Selenium的基础上封装的自动化测试框架；

以JS文件作为测试用例介质，方便前端JS开发人员、后端Java开发人员及完全不懂编码的小白进行自动化测试；其中定义了几十种常见浏览器客户端动作；

# 正文
EarthWorm AutoTesting 地龙自动化测试框架是在Dagger、Java ScriptEngine、Java Selenium的基础上封装的自动化测试框架，在Java 类中定义了几十种常见浏览器客户端动作；

EarthWorm AutoTesting以JS文件作为测试用例介质；方便前端JS开发人员、后端Java开发人员及完全不懂编码的小白进行自动化测试；

该框架除了提供对基本功能的自动化支持外，还提供了样式级别的自动化测试接口；并且用户可以在该框架下任意修改添加自己想要的测试api，方便简单；

# 目录结构如图
  ![](http://a1.qpic.cn/psb?/V13OYKPk47gl5l/E.VS94Eszu7QccrMR5tlncUUeXukHx0rXPNFJDTi6p8!/b/dOEAAAAAAAAA&bo=CwHzAQAAAAABB9g!&rf=viewer_4)

该项目是用Maven进行管理，一下是对目录的用途说明：

java：基本的java代码存放地；

bin：项目打包后，运行脚本存放地；

config/caseResult：测试日志存放地；

config/res：浏览器驱动器存放地；

config/screenshot：屏幕截图存放地；

config/testCase：测试用例存放地；


# 使用方法
maven构建后，会生成一个*.gz文件，直接解压，跟目录有go.bat,直接双击运行；项目中有提供示例用例

双击运行效果如图：
![](http://a1.qpic.cn/psb?/V13OYKPk47gl5l/1bI9wNV27DGVSM7ZMvzoYqI9mQgCA6AORMRl.BTX3dM!/b/dHEBAAAAAAAA&bo=2wPbAQAAAAAFACE!&rf=viewer_4)

# 运行结果/日志
![](http://a3.qpic.cn/psb?/V13OYKPk47gl5l/25lb062Pd9iSU7x4pXzPIbcyqn10pTjPy8USVdk*6WE!/b/dOMAAAAAAAAA&bo=uwSAAgAAAAAFAB4!&rf=viewer_4)

![](http://a3.qpic.cn/psb?/V13OYKPk47gl5l/dr3vKupDToIbVjqZlOkPSa7e2N5zLtqHf8UazPzN7bk!/b/dOMAAAAAAAAA&bo=rASAAgAAAAAFAAk!&rf=viewer_4)

# 附
目前该项目只是个初级版本，能满足常用的浏览器操作，日志也相对比较简陋，还期待感兴趣的小伙伴一起努力完善她！3Q！

# 联系我
email：Issac_czy@163.com

QQ:641146966