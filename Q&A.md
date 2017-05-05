# 基本问题
* 【Q】gather和flow的区别是什么。   
   gather是从资源中获取数据，有非iterator方式和iterator方式两种，gather是一次性执行的，执行完了就结束了。flow只能从camel的enterpoint中获取数据，是永远在后台执行的（daemon），不间断监听enterpoint中的数据，不会退出，gather只有iterator模式，获取一条数据，就实时的处理一条数据。
   
* 【Q】抓取网页时的超时时间是多少。   
   在抓取网页时，有些情况下，会卡死，本系统会有一个超时检查，如果时间超过1分钟，就失败返回，不影响后续的抓取等操作。这个时间目前是系统设死的，目的是简化使用者的脚本编写，用户知道即可，不用费精力去考虑这个超时时间的设置了。

* 【Q】gather中的save和persist有何区别   
   save可以保存到变量中，资源中，apache camel的endpoint中。是step循环中每次逐条保存的。
   persist只能将数据保存到资源中，是所有gather都处理完成后，一次性总体保存的。

# 使用和技巧问题

* 【Q】如何抓取网页事将图片以dataimage的方式内嵌在网页中。   
```
gather:
  - url: "http://news.dahe.cn/2017/04-14/108393481.html"
    extract:
        - xpath: "//div[@id='mainCon']"
        - dataimage: 
        - xpath: "innerHtml(.)"
    save: 
        to: "file://img.html"
```

* 【Q】如何抓取需要登录的网页数据。   
  可以手工在浏览器中登录，然后在脚本的head参数中贴入登录后Cookie的内容。Cookie的内容可以在浏览器的调试功能中得到，也可以使用Fiddler这样的工具抓取。  

```
    - url: "http://xxx.com/xxx/xxx"
      head:
        Cookie: !String |
            jsessionid=xxx;......
        Host: 'xxx.com'
        User-Agent: 'Mozilla/5.0 (Windows NT 6.1; WOW64; rv:53.0) Gecko/20100101 Firefox/53.0'

```

* 【Q】为什么抓到的网页数据。   
   - 有些网页有反扒机制，最常用的是head里一定要有User-Agent参数。  
   - 有些网页需要登录，可以手工登录并将head里加入Cookie参数。
   - 有些网页中需要的数据是放在javascript变量中，由页面的js代码操作document树生成。这时候不能用浏览器的原码功能，需要用Fideler这样的工具抓网页分析，因为这些工具抓下来的网页原码是不会执行js代码修改原始document的。

* 【Q】如何保留或去除html标签？   
   - 保留标签：用扩展函数innerHtml。举例：`xpath: 'innerHtml(xpath表达式)'`
   - 去除标签：用xpath表达式中的text()函数。

* 【Q】如何指定网页编码？   
   大多数网站抓取都不需要指定编码，因为网页的head中，或网页的html声明中都会指定编码，只有极个别不规范的网站需要强制指定编码，使用关键字：charset指定，举例：`charset: utf-8`：
   

* 【Q】获得和检验xpath的工具有哪些？   
   - 火狐浏览器插件：xpath。
   - 谷歌浏览器的插件：xpath helper。

* 【Q】如何提高执行效率？   
   - 优先使用regex，xpath定位清洗数据，少用script。
   - 尽早使用filter过滤掉不需要的数据。filter中尽量使用regex来计算过滤条件，少用script计算过滤条件。

* 【Q】本系统扩展的xpath函数有哪些？   
   - json()，用于jsonpath表达式，等价于用jsonpath关键字，举例：`xpath: 'json($.list)'` 等价于`jsonpath: '$.list'` 
   - innerHtml()，用于抓取带标签的内容，举例：`xpath: 'innerHtml(.)'`

* 【Q】存入elasticsearch时为什么推荐指定 _id   
   指定_id可以做到幂等性。当然，不指定也能正常工作。
   
* 【Q】在一个gather中从资源读取数据时，是逐条读取处理，还是全部读完了一起处理。   
   如果指定关键字iterator则是逐条读取处理，否则是全部读取一起处理。有些资源支持iterator，有些不支持，比如：数据库表查询，以record为单位，文本文件以行为单位，等等，这些资源都是支持iterator的。   
   

