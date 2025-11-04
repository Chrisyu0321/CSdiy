# Python Crash Course

## 二、变量和简单数据类型

### 2.1 变量

- 命名
  - 只包含字母、数字、下划线
  - 不能数字开头
  - 不能是关键字或函数名

### 2.2 第一种数据类型 字符串

用引号（单引号、双引号均可）括起的就是字符串

- 字符串的修改：

```python
bianliangname.title() # 每个单词首字母大写
bianliangname.upper() # 全部大写
bianliangname.lower() # 全部小写
bianliangname.rstrip() # 删除字符串末尾空白
bianliangname = bianliangname.rstrip() # 上述删除空白是暂时的，永久的应该重新赋值
bianliangname.lstrip() # 删除字符串开头空白
bianliangname.strip() # 删除两端空白
```

- 字符串的拼接

```python
first_name = "gao"
last_name = "xy"
full_name = first_name + " " + last_name
```

- 特殊字符

\t ——制表符，\n ——换行符，

### 2.4 数字

- 使用函数str()避免类型错误

函数str()将非字符串值表示为字符串



## 三、列表

