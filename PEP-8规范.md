##1.括号规范
结尾的方括号/圆括号/花括号应该被放置在多行内容的最后一行的第一个非空字符的正下方
```python
my_list = [
    1, 2, 3,
    4, 5, 6,
    ]
result = some_function_that_takes_arguments(
    ‘a‘, ‘b‘, ‘c‘,
    ‘d‘, ‘e‘, ‘f‘,
    )
```
或者被放置在多行内容的起始行的第一个字符的正下方
```python
my_list = [
    1, 2, 3,
    4, 5, 6,
]
result = some_function_that_takes_arguments(
    ‘a‘, ‘b‘, ‘c‘,
    ‘d‘, ‘e‘, ‘f‘,
)
```
##2.在以下情况中避免使用额外的空格：
* 在圆括号、方括号、花括号内 
```python
#符合约定的代码
spam(ham[1], {eggs: 2})
#不符合约定的代码
spam( ham[ 1 ], { eggs: 2 } )
``` 

* 在逗号、分号、冒号之前： 
```python
#符合约定的代码
if x == 4: print x, y; x, y = y, x
#不符合约定的代码
if x == 4 : print x , y ; x , y = y , x
```
* 不要在指示关键字参数或参数默认值的 = 符号两端使用空格:
```python
#符合约定的代码
def complex(real, imag=0.0):
    return magic(r=real, i=imag)
#不符合约定的代码
def complex(real, imag = 0.0):
    return magic(r = real, i = imag)
```
##3.变量的命名
常量 : 大写加下划线
```python
USER_CONSTANT
```
对于不会发生改变的全局变量，使用大写加下划线。

私有变量 : 小写和一个前置下划线
```python
_private_value
```
Python 中不存在私有变量一说，若是遇到需要保护的变量，使用小写和一个前置下划线。但这只是程序员之间的一个约定，用于警告说明这是一个私有变量，外部类不要去访问它。但实际上，外部类还是可以访问到这个变量。

内置变量 : 小写，两个前置下划线和两个后置下划线
```python
__class__
```
两个前置下划线会导致变量在解释期间被更名。这是为了避免内置变量和其他变量产生冲突。
##4.函数与方法的命名
函数与方法：小写字母加下划线
函数参数：小写字母加前置下划线
##5.类的命名
类总是使用驼峰格式命名，即所有单词首字母大写其余字母小写

对于基类而言，可以使用一个 Base 或者 Abstract 前缀
```python
BaseCookie
AbstractGroup
class UserProfile(object):
    def __init__(self, profile):
        return self._profile = profile

    def profile(self):
        return self._profile
```


