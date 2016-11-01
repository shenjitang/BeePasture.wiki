# 异步模式
异步模式也称作流模式，一条数据从一个步骤流到下一个步骤。
比如文件，每读一行就流下去，而不是全部读完后再交给下一步执行。
再比如sql查询，每一条记录都会直接流到下一个步骤。等等等等。

# 异步模式的实现
异步模式是借用apache camel实现的。因为BeePasture与camel已经融合。所以可以直接使用camel的seda，mqtt等所有component。
* 顶级key: camel
 - camel：
 <br> 只有key，没有value，系统会创建一个缺省的camelContext
 - camel: "file:camel-context.xml"
 <br> 可以指定camel context配置文件，系统将使用这个配置文件中的camelContext。
* 顶级key: flow
 <br> flow和gather是差不多的，区别在于url的内容。flow的url内容为camel的endpoint。意思是从这个endpoint监听数据，一有数据则马上取出处理。其处理过程，比如extract, script, regex, xpath, save等等子key和gather一样。
* gather中每一步的子key: iterator
 <br> 没有value，用于指出是流模式（迭代）。每一条数据都直接流向下一步。

# 举例：
```
camel:
gather:
    - url: "ftp://user@host/home/test/ws/logs/app.log.2016-10-27?password=test123"
      iterator: 
      filter: '${it.contains("operate:") && it.contains("operatedata:")}'
      save: 
          endpoint: "seda:app.logs"
          property:
              datetime: 
                  regex: '[0-9]{4}-[01][0-9]-[0-3][0-9][\s][0-2][0-9]:[0-5][0-9]:[0-5][0-9]'
              user: '${str.regex(it, " user:(.*?);", 1)}'
              operate: '${str.regex(it, ";operate:(.*?);", 1)}'
flow: 
    - url: "seda:app.logs"
      extract:
        - marshal: 
          type: csv
          newline: 
          head: ["datetime", "user", "operate"]
      save:
        endpoint: "log:log.result"
```
上例中，第一行，声明一个camel的context。第二行gather的步骤从ftp中下载文件。因为有键：iterator，所以是每取一行就处理。filter过滤掉不包含"operate:"和"operatedata:"的行。
然后递交到camel的endpoint: "seda:app.logs"中。
flow中的步骤是从"seda:app.logs"中取出数据，然后marshal成csv格式。最后输出到日志中。当然，也可以输出到mqtt，file，ftp等等所有camel支持的endpoint中。