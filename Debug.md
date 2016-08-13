# 调试
执行的时候带上环境参数：-Ddebug=true 
> java [-d] -Ddebug=ture [-DfileEncoding=utf8|gbk|...] -jar BeePasture-camel-1.0.jar 

命令提示符：
cmd:/> 
见到这个提示符，就可以输入命令了，命令语法为 
> cmd:/> cmd 参数

# 命令说明（cmd）

* ? 说明：help 打印帮助信息
* n 说明：next 执行下一步
* l list 说明：list 列出变量名
* p [varname]   说明：print 打印变量内容
* e             说明：exit 退出debug模式，执行到底
* q             说明：quit 退出程序
* s [varname] [charset] [filename]   说明：save 保存变量到文件。varname 缺省it，chartset缺省gbk，filename缺省 varName + "_" + System.currentTimeMillis() + ".debug"。参数只能从后往前省略。不能省中间的参数。
* t [varname] [key]=[value]   说明：test 针对变量做测试，变量是it可以省略，key有：xpath,jsonpath,regex,script

