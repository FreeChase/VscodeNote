# 技巧

## 正则表达式替换指定部分

现在存在代码
```c
void anti_test(u8 num)
{

}

void main(void)
{
    u8 anti_value;

    anti_test(0);
}
```
想替换成如下格式
```bash
void ANTI_test(u8 num)
{

}

void main(void)
{
    u8 anti_value;

    ANTI_test(0);
}

```
则正则表达式可写成如下格式

```bash
# find
(anti_)(.*)\(
# replace
ANTI_$2(
```


## 折叠代码快捷键

VS Code 默认的折叠 / 展开快捷键：

【折叠 Fold】
- 折叠当前区域  
  Windows/Linux: Ctrl + Shift + [  


- 折叠所有区域  
  Windows/Linux: Ctrl + K ，Ctrl + 0  


- 按级别折叠（1~9）  
  Windows/Linux: Ctrl + K ，Ctrl + 1~9  



【展开 Unfold】
- 展开当前区域  
  Windows/Linux: Ctrl + Shift + ]  


- 展开所有区域  
  Windows/Linux: Ctrl + K ，Ctrl + J  



【小技巧】
1. “Ctrl+K” 是前缀键：按了 Ctrl+K 后松手，再按下一个按键  
2. 打开快捷键设置：Ctrl + K Ctrl + S，搜索 fold 进行自定义
3. 注意，目前存在BUG，折叠文件后，需要重新打开文件再展开，不然一直折叠

## 配置全局宏定义

```bash
ctrl+shift+P ->
c/c++ : Edit Configuration（JSON）->

"defines":[
"xxx"        // xxx即为目标增加宏定义
]

```