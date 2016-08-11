脚本以yaml格式书写，顶层键只有4个，分别是resource, var, gather, persist。

# resource 资源
    定义数据的读取源和写入点。比如jdbc, file, mongodb等。
# var 数据
    数据保存在变量中，变量没有类型，变量可以定义，也可以不定义，如果不定义，在第一次使用的时候自动生成，变量任何地方都可以使用。
# gather 处理
    对数据进行获取，清洗，保存。可以在这里对数据使用,xpath, jsonpath, regex, script等处理。
# persist 保存
    将变量中的数据保存到指定的资源中