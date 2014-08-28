# 乱笔记

+ CoffeeScript 方法作为第一个参数

```coffeescript

x( (n) -> n+1  , 5) #parse error
x ((n) -> n+1) , 5 #fixed
```
http://stackoverflow.com/questions/6578374/pass-a-function-as-a-first-argument-in-a-function-call-in-coffeescript