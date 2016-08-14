# 语法
## 以uri的形式声明

资源只需要在需要的地方以符合uri规范的方式书写即可。比如: <br>

> http://www.google.com/somepage <br>
> file://D:/temp/abc.txt <br>
> mongodb://localhost:27017/test <br>
> ......


## 在resource键中声明
资源可以在需要用到的地方直接以uri的格式声明，也可以在resource键中声明。 在resource键中声明的作用有两个
* 可以命名资源（key），在需要用到的地方可以直接使用名字来引用。
* 如果资源需要在uri之外声明额外的参数，或者不愿意在uri中声明参数。比如：
```
resource: 
    db: 
        url: "jdbc:jtds:sqlserver://localhost:1433/test"
        username: sa
        password: "12345678"
```
## 参数
resource 的参数分为声明时参数，读取时参数和写入是参数三种。
- *声明时参数*是静态的在声明资源时定义的参数，比如jdbc资源的username和password.
- *读取时参数*是在读取资源时用的参数，在gather键下直接指定。比如下边对资源db的读取需要参数指定*读取时参数*：sql。
```
gather:
    - url: db
      sql: "select * from hello_man"
```
- *写入时参数*是在往资源中写入时用的参数，在指定resource或resource名称引用的同级指定。比如下边对资源db的写入需要参数指定*写入时参数*：sql。
```
persist:
    stockList.o_cursor: 
        resource: db1
        sql: "insert into tstock (VARNAME, WRTWGHTS, print_date) values ('${o_cursor.VARNAME}', '${o_cursor.WRTWGHTS}', '${stockList.print_date}')"
```


# Beepusture 的资源声明

## http
    url： "http://host:port/path?param=value..."
- 读取时参数：
> head: 指定http头
> post: 指定http的方法为post，post的值为post的内容。如果是get方法，就不用写了，参数写在url里面。
> put: 指定http的方法为put，post的值为post的内容。
## jdbc
    jdbc:jtds:sqlserver://localhost:1433/test
- 通用jdbc url表达式，支持mysql, sqlserver等数据库，其他类型的数据库需要jdbc的jar包，修改Beepusture-xxx.jar中的classpath配置。
  参数与jdbc连接参数一致。
- 读取时参数：
> sql: sql语句
- 写入时参数：
> sql: sql语句
## mongodb
    mongodb://localhost:27017/test
- 写入时参数：
> _id: 指定那个字段作为_id
## elasticsearch

- 写入时参数：
> _id: 指定那个字段作为_id

## dir
    url: "dir://d:/temp?filefilter=*.xml"
- 读取指定目录下的文件列表，列表中的成员是java.io.File的实例。
- 声明时参数：
** filefilter 文件名通配符过滤，可以使用逻辑运算符，|,&
** dirfilter 目录名通配符过滤，可以使用逻辑运算符，|,&

## file
    url: "file://d:/temp/cityList.txt?encoding=utf8"
*    声明时参数： <br>

1.    encoding 编码 <br>
2.    format  取值：plant|yaml|json|csv|excel|line  plant为缺省，不转格式直接读取或写入文件。 line为读取用参数，每一行为一个变量单元。 <br>

## excel
    url: "exel:////d:/temp/sample.xls"
- excel文件，目前只支持读取。读取返回类型为Map<String, List<List<String>>>。key为sheet名，value为每一行数据的列表。

## camel
对apache camel进行访问。（详见文档：[[Integration with Apache Camel]]）
*    声明时参数 <br>

1.    url: camelContext:camel_content_file_name.xml
uri的schema是camelContext。SchemeSpecificPart（schema:后边的部分）为apache camel的声明文件的文件名。如果不写，程序会自动构造一个缺省的CamelContext。 <br>
2.    gather: 对于camel中component的引用和处理（实时异步）。同主key的gather。主key的gater的url，是变量或者资源，是同步执行的。这里的gather，语法和主key的一样，但url是camel的url，可以是mq,direct,seda,ftp,http,sql,mongodb,zookeeper....详见apache的手册：http://camel.apache.org/components.html <br>