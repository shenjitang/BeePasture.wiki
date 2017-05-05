# 基本问题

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
