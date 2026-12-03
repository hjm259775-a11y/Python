# OOP

**面向对象编程思想**



**特性：**

-   代码复用
-   可扩展性



==**例如：**==

-   张三打开了505教室门
-   李四打开了506教室门

**面向过程：**

根据业务功能编写 C 程序实现功能，两条程序完成。

**面向对象：**

通过泛化的过程，扩大思考范围，将具有共同属性和行为的事物抽象成类。

**分成两类：**

**人类**

-   属性：姓名
-   行为：开门

**门类**

-   属性：门号
-   行为：被打开



==**示例：**==

思考：张三把5吨重的大象装进海尔冰箱分几步？

**人类：**

-   属性：`name`
-   行为：`take_elephant` / `open_door` / `close_door`

**大象类：**

-   属性：`weight`
-   行为：被人拿起 / 装进冰箱

**冰箱类：**

-   属性：`singe`（原图标注）
-   行为：被打开 / 被关闭 / 装大象



==**类：**==

将公共属性和行为封装的一种数据类型。

类中包含两个重要的成员：

-   属性（变量）
-   行为（功能 / 方法 / 函数）

==**对象：**==

-   理解：类中的某一个具体个体。

-   抽象 → 具体。

    

**核心概念总结**

| 概念     | 说明                                   |
| -------- | -------------------------------------- |
| OOP      | 面向对象编程思想                       |
| 面向过程 | 根据业务功能编写程序实现功能           |
| 面向对象 | 将事物抽象成类，通过类组织属性和行为   |
| 类       | 将公共属性和行为封装的一种数据类型     |
| 属性     | 变量，用于描述事物的特征               |
| 行为     | 功能、方法、函数，用于描述事物能做什么 |
| 对象     | 类中的一个具体个体                     |

  





## 类和对象

==**类：**==

将公共属性和行为封装的一种数据类型。

类中包含两个重要的成员：

-   属性（变量）
-   行为（功能 / 方法 / 函数）

==**对象：**==

-   理解：类中的某一个具体个体。

-   抽象 → 具体。

    

### 创建类

```py
class 类名:
class 类名():
```



```py
class lei:
    name = 'zhangsan' # 属性

    def kaimen(self): # 行为
        print(f"{self.name}打开了门")
```

>   注意：self 的本质
>
>   -   `self` 不是 Python 的关键字，而是一种约定俗成的参数名称。
>   -   `self` 代表调用当前类的属性。
>   -   `self` 是实例方法的第一个形参。
>   -   通过对象调用实例方法时，Python 会自动传入该对象，不需要手动传递。





### 调用



```py
class lei:
    name = 'zhangsan'

    def kaimen(self):
        print(f"{self.name}打开了门")


shili = lei() # 将要操作的类用变量装起来，避免在堆中创建对象，默认值永远都是张三的问题（起个代号）
shili.name = 'liucheng' # 将shili这个对象里的name改成liucheng
shili.kaimen() # 会输出liucheng打开了门

p1 = lei()
p1.name = "huangyueying"
p1.kaimen() # 输出huangyueying打开了门
```





冷知识：输出id(Person)和输出id(Person()) 

*   输出id(Person)：类定义时类本身的地址

*   输出id(Person())：创建对象后的对象地址

其实无关紧要，所以我没用特殊格式







## 构造函数

**构造方法：**

-   创建对象时，为其属性赋初值（初始化属性的意思）
-   **创建对象时，执行其构造函数**
-   **如果没有显式的写出构造方法，则系统会提供一个默认的无参构造方法**
-   如果显式的写出了任何一个构造方法，则系统将不会提供默认的无参构造方法

>    创建对象时执行的是类中的 `__init__` 函数





**无参构造函数：**

````py
class lei:
    username = None
    password = None

    def __init__(self): # 无参构造函数
        print("构造函数")

    def shuchu(self):
        print(f"mingzi:{self.username},mima:{self.password}")

duixiang = lei() # 输出“构造函数”
duixiang.shuchu() # mingzi:None,mima:None
````





**有参构造函数：**

```py
class lei:
    username = None
    password = None

    def __init__(self,username,password): # 有参构造函数
        self.username = username # 加了self代表当前对象的变量，不加self的是参数
        self.password = password
        print("构造函数")

    def shuchu(self):
        print(f"mingzi:{self.username},mima:{self.password}")

duixiang = lei("liucheng",123) # 输出“构造函数”
duixiang.shuchu() # mingzi:liucheng,mima:123
```

>   **self关键字**
>
>   -   定义在类中的函数，必须增加参数self，参数self不需要传递参数。
>   -   作用只在于在函数内部调用类中的成员变量。
>   -   `self` 表示当前对象。其实就相当于`lei()`，这么想就行了，当然，要是越想越绕那还是不想了



>   `__init__()` **就相当于给新创建的对象提供了一个自动初始化的机会。**





## 魔术方法

**格式：以双下划线开头，以双下划线结尾的**

构造函数本身其实就是一种魔术方法

![image-20261128173309264](https://raw.githubusercontent.com/hjm259775-a11y/image-hosting/main/test/20261128181243059.png)

这些都是魔术方法







### `__str__`

**将对象以自定义字符串的形式进行输出**



```py
class xuesheng:

    name = None
    age = None
    fenshu = None

    def __init__(self,name,age,fenshu):
        self.name = name
        self.age = age
        self.fenshu = fenshu

    def __str__(self):
        return f"mingzi:{self.name},nianling:{self.age},fenshu:{self.fenshu}"


wo = xuesheng("liucheng","21","100")
print(wo) # mingzi:liucheng,nianling:21,fenshu:100
# 可以看到，这里原本要输出这个对象的地址的，但是在写了__str__之后却改成了返回的格式
```





### `__lt__`

**对对象之间的比较规则进行自定义**

**可以用`> `或者`<`**（最好用`<`）



```py
class xuesheng:

    name = None
    age = None
    fenshu = None

    def __init__(self,name,age,fenshu):
        self.name = name
        self.age = age
        self.fenshu = fenshu

    def __lt__(self,other):
        return len(self.name) < len(other.name) # 比的是名字的长度

s1 = xuesheng("huangyueying","18","100")
s2 = xuesheng("liucheng","21","98")

print(s1 < s2) # False huangyueying名字比liucheng长
```





### `__le__`

**对对象之间的比较规则进行自定义**

**可以用`>= `或者`<=`**（最好用`<=`）



```py
class xuesheng:

    name = None
    age = None
    fenshu = None

    def __init__(self,name,age,fenshu):
        self.name = name
        self.age = age
        self.fenshu = fenshu

    def __le__(self,other):
        return len(self.name) <= len(other.name) # 比的是名字的长度

s1 = xuesheng("huangyueying","18","100")
s2 = xuesheng("liucheng","21","98")

print(s1 <= s2) # True huangyueying名字确实比liucheng长
```





### `__eq__`

**设置对象之间是否相同的同意规则**

**可以用`==`**



```py
class xuesheng:

    name = None
    age = None
    fenshu = None

    def __init__(self,name,age,fenshu):
        self.name = name
        self.age = age
        self.fenshu = fenshu

    def __eq__(self,other):
        return self.name == other.name and self.age == other.age and self.fenshu == other.fenshu # 设定比较相等的条件

s1 = xuesheng("huangyueying","18","100")
s2 = xuesheng("huangyueying","18","100")

print(s1 == s2) # True 这个比较的是值
print(s1 is s2) # False 这个比较的是地址
```







### `__name__`

**获取当前函数定义时的名字**



```py
class xuesheng:

    name = None
    age = None
    fenshu = None

    def __init__(self,name,age,fenshu):
        self.name = name
        self.age = age
        self.fenshu = fenshu

    def mingzi(self):
        print(self.mingzi.__name__)

s1 = xuesheng("huangyueying","18","100")

print(s1.mingzi.__name__) # mingzi
```







## 封装



### 私有化属性

**私有化属性不能被外界访问**

**格式：**__shuxing

可以提供公共的接口设置和获取私有化属性的值

```py
class book():
    name = None
    __bianhao = None

    def xiugai(self,hao): # 用于修改私有化属性的函数，类的内部可以调用私有化属性
        self.__bianhao = hao 

    def shuchu(self): # 用于输出私有化属性的函数
        return self.__bianhao


book1 = book()
print(book1.name)
print(book1.__bianhao) # 这里会报错，因为不能直接访问私有属性 

book.__bianhao = "lele" # 这里又是为什么呢，这里是直接定义了一个新的属性叫__bianhao，和类里面那个没关系
print(book.__bianhao) # 修改这个新定义的属性

book1.xiugai("1919")  # 修改为1919
print(book1.shuchu()) # 打出
```





## 继承

**子类继承父类后，获取父类中定义的属性和方法**

**格式：**

```py
class 子类(父类):
```

>   **注意：父类中的私有化属性和函数不能被继承**



### 继承



```py
class tuxing():
    def area(self):
        print("area")

class yuanxing(tuxing):
    def area(self): 
        super().area() # 想调用父类的函数需要用super，注意这里调用了tuxing的构造函数
class juxing(tuxing):
    pass

duixiang = yuanxing()
duixiang.area() # area
```

*   如果子类函数和父类相同就会自动选用子类的函数

*   可以通过`super()`获取父类的属性和方法





### 多重继承



```py
class A:
    def area(self):
        print("areaA")
class B:
    def area(self):
        print("areaB")
class C(A,B):
    pass

c = C()
c.area() # areaA
# 很明显是哪个在前面就调用哪个的
```

*   多继承关系中，调用父类的函数时，与继承的书写先后顺序有关





## 多态

Python是一个弱数据类型语言

语法规范中天然继承多态。不需要做任何操作

```py
class dongwu:
    def jiao(self):
        print("叫叫叫")
class gou(dongwu):
    def jiao(self):
        print("大狗大狗叫叫叫")
class mao(dongwu):
    def jiao(self):
        print("哈基米哈气了")

def jiaochulai(dongwu): # 写个函数让所有的对象都可以调用
    dongwu.jiao()

cat = mao()
dog = gou()
jiaochulai(cat) # 哈基米哈气了
jiaochulai(dog) # 大狗大狗叫叫叫
```







## 异常

**编译无误，运行时出现的错误，并影响整个程序的正常执行**

**格式：**

```py
try:
	可能发生异常的代码
except:
	对于异常的处理
[else:]
	[没有发生异常时执行的代码]
[finally:]
	[无论有没有异常都会执行的代码]
```



**异常处理的方式：**（当try中发生多个异常时，输出异常对象内容为程序的执行先后顺序）

*   直接打印异常对象
*   自定义处理方式（输出或写入日志文件）
*   抛出自定义的异常信息，但是依旧报错

```py
print("程序执行前")
try:
    print(1/0)
except ZeroDivisionError as e: # 可以直接抓取父异常（一般在不知道异常对象名字的情况下，会抓取Exception）
    print(e) # 直接打印异常对象
    print("程序有异常") # 自定义处理方式
    raise ZeroDivisionError("错了") # 抛出自定义的异常信息
print("程序执行后")
```





### 自定义异常

**核心就是继承 Exception**



```py
username_database = "liucheng"
password_database = "123"

def login(username, password):
    if username != username_database:
        raise ZeroDivisionError("用户名不存在")
    elif password != password_database:
        raise ZeroDivisionError("密码错误")
    else:
        print("ok")


# 编写main函数测试登录功能
if __name__ == "__main__":
    while True:
        username, password = input("请输入用户名和密码:").split()
        try:
            login(username, password)
        except ZeroDivisionError as e:
            print(e.msg)
        else:
            break
```

`if __name__ == "__main__":`这是 Python 的一个特殊判断。

-   如果当前 `.py` 文件是直接运行的，`__name__` 的值就是 `"__main__"`。
-   如果当前文件是被其他 Python 文件导入的，`__name__` 就是模块名。

所以这句话的意思是：**只有直接运行当前文件时，才执行下面的登录测试代码。**





## 深浅拷贝

在Python中，对象赋值时默认使用的是浅拷贝

浅拷贝会创建一个新对象，但是这个新对象中的一些元素仍然是原对象中元素的引用。因此，当原对象中引用的对象发生变化时，新对象中相应的元素也会发生变化。

深拷贝则是完全复制了一份原对象的副本，包括所有的嵌套对象，而不是仅仅复制了它们的引用。



**格式：**

| 方式              | 说明   |
| ----------------- | ------ |
| `copy.copy()`     | 浅拷贝 |
| `copy.deepcopy()` | 深拷贝 |





### **浅拷贝**

```py
list1 = [1,2,3,4,5,6]

print(list1)

# 切片
print(list1[:])

# 内置函数copy()
print(list1.copy())

# 使用copy模块的copy方法
print(copy.copy(list1))
```





```py
import copy

list1 = [1,[1,2],3]
list2 = copy.copy(list1)

# 浅拷贝会复制第一层元素的引用，所以如果里面对象一样，则内存地址一致
print(id(list1[0])) # 140723479046584
print(id(list2[0])) # 140723479046584

list1[0] = 4
print(list1) # [4, [1, 2], 3]
print(list2) # [1, [1, 2], 3]

list1[1][0] = 5
print(list1) # [4, [5, 2], 3]
print(list2) # [1, [5, 2], 3]

# 浅拷贝会复制第一层元素的引用，所以如果里面对象一样，则内存地址一致，一个4一个1，肯定不一样
print(id(list1[0])) # 140723479046680
print(id(list2[0])) # 140723479046584
```

>   **只复制第一层，但内层共享地址**
>
>   **浅拷贝会复制第一层元素的引用，而不是重新创建第一层元素。**
>
>   **如：**[1,2,3,[1,2],4]则只会复制第一层，但是里面的[1,2]显示的是原本内存的地址值



### 深拷贝



```py
import copy

list1 = [1,[1,2],3]
list2 = copy.deepcopy(list1)

print(id(list1[0])) # 140723479046584
print(id(list2[0])) # 140723479046584

list1[0] = 4
print(list1) # [4, [1, 2], 3]
print(list2) # [1, [1, 2], 3]

list1[1][0] = 5
print(list1) # [4, [5, 2], 3]
print(list2) # [1, [1, 2], 3]

print(id(list1[0])) # 140723479046680
print(id(list2[0])) # 140723479046584
```

>   **通过递归的方式，完全copy原对象，和原对象完全独立**



## 闭包

**内部函数调用了外部函数的成员，把这种现象叫做闭包**



```py
def outer():
    print("这是一个外部函数")
    username = "zhangsan"  # 局部变量
    def inner():
        print("这是一个内部函数")
        print("username:", username)
    return inner

res = outer() # 这是一个外部函数
print(res) # <function outer.<locals>.inner at 0x0000021A7FC1D6C0>
print(res())
# 这是一个内部函数
# username: zhangsan
```

>   *   内部函数使用了外部函数的成员变量
>
>   *   外部函数调用完毕时，会弹栈，内部函数会牵制外部函数弹栈
>
>   *   外部函数的局部变量会强制保存，类似于成员变量
>
>   *   资源浪费





## 生成器

### **列表生成器**

**格式：**

```py
(x操作 for x in 列表 if 条件)
```



```py
list1 = (x for x in range(3))
print(list1) # <generator object <genexpr> at 0x000001ECC76ADC00>

print(next(list1)) # 0
print(next(list1)) # 1
print(next(list1)) # 2
print(next(list1)) # StopIteration 一共就三个，多写会报错

# 上下两种方法都可以遍历

try:
    while True:
        print(next(list1))
except StopIteration:
        print("结束")
```

-   列表生成器会返回一个 generator 对象
-   原理是一个算法，快速生成一个列表

*   **生成器生成的不是一个列表，而是一个 generator（生成器对象）**



| 对比                   | 列表       | 生成器         |
| ---------------------- | ---------- | -------------- |
| 数据存储               | 保存元素   | 按需生成元素   |
| 获取元素               | 索引、遍历 | `next()`       |
| 是否能重复遍历         | 可以       | 不可以直接重复 |
| 是否支持索引           | 支持       | 不支持         |
| 是否一次性生成所有数据 | 是         | 否             |



### yield 关键字

**可以控制函数的运行过程：**

*   当函数使用`yield`关键字后，函数不会执行，函数的控制不是自己，而是`generator`对象

*   在函数中使用`yeild`关键字，函数直接返回一个生成器对象，不输出任何内容。
*   `yield`关键字具备返回功能，等价于为函数打断点标记
*   使用`next()`可以控制函数的输出行。

*   `yield`键字可以返回返回值



```py
def test1():
    print("heyiwei")
    return "A"
res = test1()
print(res)
# heyiwei
# A

# return和yield进行对比

def test2():
    print("liucheng")
    yield "B"
    print("liucheng")

res = test2()
print(next(res))
try:
    while True:
        print(next(res))
except StopIteration:
    print("jieshu")
# liucheng
# B
# liucheng
# jieshu
```





| 对比项           | return               | yield                         |
| ---------------- | -------------------- | ----------------------------- |
| 作用             | 返回结果             | 生成一个值                    |
| 函数执行         | 执行后立即结束       | 执行后暂停                    |
| 是否可以继续执行 | 不可以               | 可以，通过下一次迭代继续执行  |
| 返回结果         | 一个返回值           | 一个生成器（Generator）       |
| 内存占用         | 通常一次性返回结果   | 可以逐个生成数据，节省内存    |
| 使用场景         | 普通函数             | 生成器函数、惰性计算          |
| 多次使用         | 执行到 return 就结束 | 可以使用多个 yield 依次生成值 |





## 迭代器

### 迭代对象

**能使用for循环遍历的，肯定是可迭代对象**

可以验证是否为可迭代对象

```py
from collections.abc import Iterable # 导入生成器

s = "this is string"
print(isinstance(s, Iterable))  #True

a = 10
print(isinstance(a, Iterable))  #False

ls = []
print(isinstance(ls, Iterable))  #True
```



顺便一提，isinstance是个可以判断类型是否相同的函数

```py
from collections.abc import Iterable, Iterator
print((isinstance(100,int))) # True
print((isinstance("100",str))) # True
```





### 迭代器

**能够被全局函数next调用，并且返回下一个值得对象，就是迭代器**

>   **==结论==：凡是可以作用于for循环的对象都是iterable类型；**
>
>   **凡是可作用于next()函数的对象都是iterator类型；**
>
>   **可迭代对象不一定是迭代器，迭代器都是可迭代对象**

迭代器其实就是个`generator`——————生成器对象

```py
from collections.abc import Iterable, Iterator
from operator import truediv
from os import times_result

l = [] # 列表
d = () # 元组
t = {} # 字典
str = "100"
ini = 100

print(isinstance(l,Iterator))
print(isinstance(d,Iterator))
print(isinstance(t,Iterator))
print(isinstance(str,Iterator))
print(isinstance(ini,Iterator))

# 很遗憾，都不是迭代器

xinl = iter(str) # 可以将其转化为迭代器
print(isinstance(xinl,Iterator)) # True

while True:
    try:
        print(next(xinl))
    except StopIteration:
        break
# 1
# 0
# 0
```

>   可迭代对象不一定是迭代器
>   迭代器可以使用`next()`进行迭代对象
>   迭代器一定是迭代对象





## 装饰器



### 函数装饰器



#### 无参函数装饰器

**在不改变原有代码的情况下，对函数本身进行增强**（更像是一种思维）

**用于对某个函数的功能进行增加**

在加工时创建一个全新的函数，这个新函数里装着旧函数和加工的语句，最后返回这个新函数，将新函数赋值给旧函数的名字

```py
def hanshu():
    print("本来就有")

def jiagong(func): # func代表传函数
    def zhongjiang():
        func()
        print("增加功能")
    return zhongjiang


hanshu = jiagong(hanshu) # 这里赋值的是zhongjiang函数的地址值

hanshu()
# 本来就有
# 增加功能  就这么实现了
```

>   错误示范：
>
>   ```py
>   def hanshu():
>      print("本来就有")
>   
>   def jiagong(func):
>          func()
>          print("增加功能")
>   
>   hanshu = jiagong(hanshu) # 无返回值，压根无法赋值
>   hanshu()
>   ```



**优化一下**

```py
def jiagong(func):
    def zhongjiang():
        func()
        print("增加功能")
    return zhongjiang

@jiagong # 这是装饰器语法糖，有了它可以省去赋值hanshu = jiagong(hanshu)，不过被引用的语法糖必须在前面
def hanshu():
    print("本来就有")

hanshu()
```



#### 有参函数装饰器

要是需要添加的功能需要用到参数怎么办

```py
def yuan(name,age):
    print(name)
    print(age)


def chuancan(user,time): # 相当于添了这一层
    def jiagong(func):
        def xin(*args,**kwargs):
            print(f"shenfen:{user},shijian:{time}") # 这是新功能，需要写入参数
            func(*args,**kwargs)
        return xin
    return jiagong

hanshu = chuancan("guanli","10:00")(yuan) # 让原函数等于这一大坨，这就算是加了个新的需要参数的功能
hanshu("liucheng",21)
# shenfen:guanli,shijian:10:00
# liucheng
# 21

```



**优化一下，用语法糖：**

```py
import time

def chuancan(user,time):
    def jiagong(func):
        def xin(*args,**kwargs): # 这里写的是yuan函数的参数，压根不用管传的什么，你只管传递就行了
            print(f"shenfen:{user},shijian:{time}")
            func(*args,**kwargs) # 只管传到这儿
        return xin
    return jiagong

user = "guanli"
time = time.strftime("%Y %m %d %H %M %S",time.localtime())

@chuancan(user,time)
def yuan(name,age):
    print(name)
    print(age)

yuan("liucheng",21)
# shenfen:guanli,shijian:2026 12 02 12 54 33
# liucheng
# 21
```









**小练习：**（为下列函数增加装饰器，使其结果加 100）

```py
def shuchu(number):
    return int(number)

def jiagong(jia):
    def zhongjian(func):
        def wrapper(*args, **kwargs):
            abc = func(*args, **kwargs)
            return abc + jia
        return wrapper
    return zhongjian

jia = 100
shuchu = jiagong(jia)(shuchu)
print(shuchu("200"))
```





### 类装饰器



#### 无参类装饰器

```py
class Jiagong:
    def __init__(self, func):
        self.func = func

    def __call__(self, *args, **kwargs): # 让对象能够像函数一样，使用括号()进行调用，当你用duixiang()，这时候就会执行这个函数
        print("增加功能前")
        result = self.func(*args, **kwargs) # 你好张三
        print("增加功能后")
        return result # 执行完毕

def hanshu(name):
    print("你好", name)
    return "执行完毕"


# 创建对象，将原函数传进去
hanshu = Jiagong(hanshu)

# 调用对象
result = hanshu("张三") # 是call能让对象这么用的
print(result)

# 增加功能前
# 你好 张三
# 增加功能后
# 执行完毕
```





#### 有参类装饰器

```py
class lei:
    def __init__(self,user,time):
        self.user = user
        self.time = time

    def __call__(self,func):
        def jiagong(*args,**kwargs):
            print(f"{self.user} {self.time}")
            func(*args,**kwargs)
        return jiagong

import time
user = "guanli"
time = time.strftime("%Y-%m-%d %H:%M:%S",time.localtime())

@lei(user,time)
def hanshu(name):
    print(name)

hanshu("liucheng")
```





## 正则

**正则表达式是对字符串提取的一套规则**，我们把这个规则用正则里面的特定语法表达出来，去匹配满足这个规则的字符串。



**`re`模块提供了正则表达式的功能**，常用的有方法(match、search、findal都可以用于匹配字符串

| 方法    | 说明                                                         |
| ------- | ------------------------------------------------------------ |
| match   | 尝试在字符串的开头应用模式 ，返回Match对象，如果未找到匹配项则为None |
| search  | 扫描字符串，查找与模式匹配的字符串，返回Match对象，如果未找到匹配项则为None。 |
| findall | 返回字符串中所有匹配项的列表，re.S参数表示将有换行的字符串作为整体匹配 |
| sub     | 查找字符串中所有相匹配的数据进行替换，sub("需要替换数据","替换数据","字符串") |
| split   | 根据正则对字符串分割，返回列表                               |



本质上就是一个字符串

字符串中有固定的规则，可以用字符匹配验证这个规则。



```
```



























 

