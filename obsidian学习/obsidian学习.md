- 加粗 **加粗**
- *强调*
- ~~删除线~~
- 引用 
> 引用渲染
>>嵌套引用
- 注释文本
- %%注释文本%%
- 添加脚注[^1]，这也是一个脚注[^2]

- 图片修改长宽比
- ![picture|500x500](stm32基础/jpg/SPI寻址方式.png)

[^1]: 这是一个脚注

[^2]: 脚注2

## callout语法

- 折叠提示框（+ 和 - ）

> [!FAQ]- 这样可以折叠
> 这是折叠的内容
> 这是折叠的内容

> [!FAQ]+ 这样可以展开
> 这是展开的内容
> 这是展开的内容

- 多层嵌套
>[!FAQ] - 多层级嵌套
>> 多层级嵌套


- 具有对齐，前提是开启代码CSS片段
> [!TIP|upright] 居右对齐

> [!特定的标记] 这是标题

> [!note]

> [!abstract]

> [!summary]

> [!tldr]
 
> [!info]

>[!bug]

>[!tip]

**常见的标记**
* note
* abstract,summary,tldr
* info,todo
* tip hint,import
* success,check,done
* question,help,faq
* warning,caution,attention
* failure,fail,missing
* danger,error
* bug
* example
* quote,cite

## 插入B站视频

<iframe src="http://player.bilibili.com/player.html?isOutside=true&aid=959026749&bvid=BV1wp4y1c7jp&cid=1282492890&p=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" width="500" height="300"></iframe>

* 在 `src` 后面 `http`,在 `width`，`height` 设置长宽高
* <!--这是一行注释-->

## 双链与关系图谱
- 链接到某个文件
[[答辩]]   
- 给文件取个别名
[[答辩 | 这是我答辩的别名]]  
- 链接到文件的某个标题
[[答辩#开题答辩]]
* 链接到某个文件的文本块
[[答辩#^a76aa7]]




## 这是一个标签
#标签

## 幻灯片
---
这时一页幻灯片，通过分割线分页，每一页不能有太多内容






----



## 绘制表格
- 居中对齐

|项目|价格|库存|
|---|---|---|
|红色大香蕉|1133333元/斤|100000000斤|
|黄色大苹果|66元/斤|100斤|

- 左对齐，居中对齐，右对齐

|项目|价格|库存|
|:-|:-:|-:|
|红色大香蕉|1133333元/斤|10000000斤|
|黄色大苹果|66元/斤|100000000斤|


## Yaml
Yaml前言是从文件的第一行开始的纯文本属性的一部分。他是md文件中添加元数据的方法之一




