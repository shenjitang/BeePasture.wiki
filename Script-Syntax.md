# Beetl (Bee Template Language)
蜜蜂牧场采用的脚本引擎是<a href='http://www.ibeetl.com/'>Beetl</a>，两只蜜蜂的相遇纯属巧合。相关用法请参照<a href='http://www.ibeetl.com/'>Beetl官网</a>

# 基本语法
script: "name为${data.name}，当前日期：${date()}"  ,用引号包裹，可以用单引号或双引号，如果表达式中有双引号则用单引号包裹，如果表达式中有单引号则用单双号包裹，引号也可以用\转意。
* 字符串模板中可以使用变量，变量使用语法为: ${var|express}

# 主变量
* it: 表示这个处理步骤中计算的值（当前值）。
* _this： 表示这个gather中传入的值，也就是url中的值。
* _page: 表示这个gather中从url指定的资源中获取到的值。

# 函数
## 日期函数
* date 日期函数
 - ${date()}  取当前日期。
 - ${date( “2011-01-01” , “yyyy-MM-dd” )}  指定某一天
* dateAdd 日期计算函数
 - ${dateAdd(-30)} 30天前 
 - ${dateAdd(date(“2011-1-1”), 30)}  2011-1-1 的30天后
* smartDate  日期智能识别函数，能识别：刚刚，n分钟前，n天前，n小时前
 - ${smartDate(“30分钟前”)}


## 字符串函数str
字符串函数（str函数），用法为: str.函数名(参数1，参数2，…) 举例：${str.urlEncod(it)}， 方法如下：
* substring(String str, int beginIndex)
* substring(String str, int beginIndex, int endIndex)
* replaceAll(String str, String src, String dest)
* indexOf(String str, String indexOfStr)
* unicode2str(String str)
* urlEncod(String str, String charset)
* urlDecode(String str, String charset)
* regex(String str, String regex, int n)
* regex(String str, String regex) 

## 字符串函数StringUtils   
StringUtils是一个强大的字符串处理工具，它来自 apache common lang3 V3.2.2 。
方法请参考 <a href="http://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/StringUtils.html">org.apache.commons.lang3.StringUtils </a> 的API说明。其方法强大灵活。都可以使用。   
```
      save:
        to: _this
        property:
            _id:
                script: '100ppi_${StringUtils.substringAfterLast(_this.url, "/")}'

```


