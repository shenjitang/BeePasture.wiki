# 语法
## 以uri的形式声明

资源只需要在需要的地方以符合uri规范的方式书写即可。比如: <br>

> http://www.google.com/somepage <br>
> file://D:/temp/abc.txt <br>
> mongodb://localhost:27017/test <br>
> ......


## 在resource块中声明
资源可以在需要用到的地方直接以uri的格式声明，也可以在resource块中声明。 在resource块中声明的作用有两个
* 可以命名资源（key），在需要用到的地方可以直接使用名字来引用。
* 如果资源需要在uri之外声明额外的参数，或者不愿意在uri中声明参数。比如：
```
resource: 
    db: 
        url: "jdbc:jtds:sqlserver://localhost:1433/test"
        #databaseName: test
        username: sa
        password: "12345678"
```
# Beepusture 的资源声明

## http

## jdbc

## mongodb

## elasticsearch

## dir

## file

## excel

## camel
