脚本以yaml格式书写，顶层键只有4个，分别是resource, var, gather, persist。


# resource 资源
定义数据的读取源和写入点。比如jdbc, file, mongodb等。
# var 数据
数据保存在变量中，变量没有类型，变量可以定义，也可以不定义，如果不定义，在第一次使用的时候自动生成，变量任何地方都可以使用。<br>
数据声明：
* 单一数据声明
```
var:
    #空值声明，只声明数据名（变量名）
    varName1: []
    #单一数据声明
    varName2: "value"
```
多数据声明(数组)，下边例子中的varName1,varName2,varName3是等价的。注意varName3的声明，固定语法：n..m someString${i}，..表示从什么到什么，可以是数字，可以是单个字符，系统会转换成多个，${i}就是前面..中范围迭代的值。
```
var:
    varName1: '["var-a", "var-b", "var-c"]'
    varName2: 
        - var-a
        - var-b
        - var-c
    varName3: "a..c var-${i}"
```

# gather 处理
对数据进行获取，清洗，保存。可以在这里对数据使用,xpath, jsonpath, regex, script等处理。
gather的子健有除了自身需要的固有子健外，也包括url子健中资源所需要的*读取时参数*，详见Resource <br>
gather的固有子健说明
* url：每一个gather块，都必须有一个url。这个url的内容是可以是：资源或资源的引用，包含资源的数据变量，包含资源的数据变量的字段（这种情况数据变量用with键指定）
* with: 当url的值为包含资源的数据变量的字段时指定数据变量。
* extract: 清洗处理，他的值为一个数组，按顺序执行。数组中的元素是一对key:value。key的值有：xpath, jsonpath, regex, scrpit四种
```
gather:
    - url: "http://36kr.com/newsflashes"
      extract:
          - xpath: "//body/script[4]"
          - script: "${it.substring(10)}"
          - script: '${it.replaceAll("[|]", "")}'
          - jsonpath: "$.newsflashListnewsflash"
```
上例中对资源 http://36kr.com/newsflashes 进行获取，然后对获取的内容进行处理，先用xpath截取document数中的数据部分。再用script将数据中前面10个字符串删除（得到干净的数据json字符串），再将所有的|符号删除，最后通过json的key: newsflashListnewsflash获取想要的数据。  

* filter: 过滤器。值为脚本，脚本返回true，则通过，返回false则忽略。
* marshal: 值为json, csv两种。表示将数据marshal成json或csv。   
  * type: 指定marshal的类型，可以选择：json，csv
  * newline: 每条数据marshal成字符串后是否加换行符。
  * delimiter： 只对csv起作用，指定分隔符，缺省为英文逗号。
  * head: 只对csv起作用，指定csv的头。以数组的方式书写。`head: ["id", "name", "title", "price"]`
* unmarshal: 值为json, csv两种。表示将数据从json或csv unmarshal成数据结构。   

* dataimage: 这个key不需要有值。表示下载网页的时候，网页中的图片以data:image/type;base64的形式嵌入网页中。
* iterator: 无值。指定为流模式，流模式说明详见 [[Asynchronous]]
* Deprecated key。一些处理数据的关键字：xpath, regex, script, javascript。这些key作为gather下的key是过时的，建议放在extract关键字下。因为extract下是按顺序执行的。当这些key放在gather关键字下时，其处理顺序是：xpath, regex, script, javascript，与其在文本中的位置无关。

* save: 保存数据到变量或资源中
    * to: 直接写字符串，就是数据名或资源名。如果用了with。这里可以填：_this。表示保存到with指定的变量中。
        * array 也可以写一个数组。数组中每一项都会执行。
            * var: var name。保存到这里指定的变量（数据名）中
            * resource: resource name。保存到这里指定的资源中
            * filter: 过滤表达式，ture，保存，false，忽略
        
    * property：将变量结构化，获取字段内容。property的值是一个map。key为字段名，value为处理取值逻辑，可以用extract, script, regex, jsonPath, xpath。
        * save to 字符串 例子：
``` 
      save: 
          to: info
          property: 
              id:
                  script:"36kr_7x24h__${it.id}"
              publishTime: 
                  script: "${it.published_at}"
                  type: date
                  format: "yyyy-MM-dd hh:mm:ss"
              ruiyunInfoSource:
                  script: "36kr"
```

        * save to array 例子：  

```
    save:
      to: 
        - var: cityList2
          filter: '${it.length() <= 2}'
        - var: cityList3
          filter: '${it.length() > 2}'

```
property中字段后可以直接写xpath表达式，也可以有若干子key, 子key说明如下：
* xpath 对内容进行xpath截取。 
* regex 正则表达式，针对当前变量。
* script 脚本 变量说明
    - it step中的url的取值，如果url是资源，就是资源的内容，比如url是http://xxx.xx.x/，那么it就是网页的内容，在extract的处理步骤中，it是上一个步骤的处理结果。如果是direct，it就是url中指定的变量或变量的属性值（有with语句）。在property中，如果字段本身有值，it就是这个字段的值，如果没有，就是空。
    - _page step中的url的原始取值，
    - _this 如果有with语句，就是with指定的变量。如果url是变量，_this就是这个变量。如果url是资源，_this就是资源的名称或资源的url（也就是yaml脚本中url键的值）
    - _item 在property外，等同与it，在property中，it会相应改变，而_item就是进入property之前处理_page的结果。
    - _ 如果_this是一个map，那么map中会有一个特殊key“_”，这个key的内容就是_item。
    _ _with 在有with语句的step中，等同与_this。否则无此变量。
    - extract 将regex,script,xpath,jsonpath等进行组合处理。
    - type 指明property的类型取值有： string， int, long, double, float, date, string[], boolean
    - split 对于type为string[]有用，指定字符串分隔符。
    - format 对于type为date有用，指定日期格式，格式语法等同于java.text.SimpleDateFormat。 更近一步，对于月份日时分秒为单个数字的，可看做是前面有0,比如：2014-8-7 可以用yyyy-MM-dd来解析，不会出错。
    
    
# persist 保存
将变量中的数据保存到指定的资源中