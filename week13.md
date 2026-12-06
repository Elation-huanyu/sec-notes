# Week 13 · Linux 命令行

## 环境
- Ubuntu 22.04.5 LTS (jammy)，VMware 虚拟机
- 终端：Ctrl + Alt + T
- 基于 Debian → 包管理用 apt

## 命令的结构
命令名 + 空格 + 参数
例：cat /etc/os-release
（少了空格，bash 会把整串当成一个程序名）

## 五个通用动作
| 动作 | Windows | Linux |
|---|---|---|
| 我在哪 | pwd | pwd |
| 这有什么 | ls | ls |
| 进去 | cd | cd |
| 看内容 | type | cat |
| 找关键词 | Select-String | grep |

## 路径
- Linux 只有一个根 /
- ~ = /home/你的用户名
- /etc 配置、/var 日志、/tmp 临时、/bin 程序

## 今天踩的坑
- cd/、cd~、cat/etc/... 全部因为少了空格
- bash 报错："command not found" / "No such file"

- ## 今天的命令实录

- whoami：看当前用户（拼错成 whoi，bash 提示了正确写法）
- uname -a：内核 6.8.0-149-generic，x86_64
- df -h：/dev/sda3 39G，已用 16G，可用 22G
- tmpfs 是内存盘，重启清空

## 路径

### 绝对 vs 相对
- 绝对：以 / 开头，从根目录算。例：/etc/os-release
- 相对：不以 / 开头，从当前目录算。例：./a.txt、../etc

### 特殊符号
- `.`  当前目录
- `..` 上一级
- `~`  家目录
- `-`  上一次的目录

### Tab 补全
打一半按 Tab，自动补全路径。不会拼错，最省时间。

### 实验
mkdir lab → cd lab → touch a.txt → cd .. → cd - 
观察 pwd 的变化

## 补充
- `cd` 不带参数 = 回家（等同 cd ~）
- `cd -` 在最近两个目录间来回切换，并打印目标路径
- 提示符里的 ~/lab 就是当前位置，不一定要 pwd

## 文件操作

| 命令 | 作用 | 注意 |
|---|---|---|
| cp | 复制 | 复制目录要 -r |
| mv | 移动 / 重命名 | 目录不用 -r |
| rm | 删除 | 没有回收站；删目录要 -r |

## 重定向
echo "内容" > 文件    覆盖写入
echo "内容" >> 文件   追加写入

## rm 四条铁律
1. 删前先 ls
2. 不用 rm -rf *
3. 不在 / 下用通配符
4. 拿不准加 -i

## 三条规则
- 成功时通常无输出，「没反应」就是「成了」
- 空输出 = 空目录
- 路径末尾加 / 表示目录

## 退出码
echo $?   → 0 成功，非 0 失败

## 权限

### ls -l 的十位
-rw-r--r-- 
第一位：- 文件 / d 目录 / l 链接
2-4：所有者  5-7：同组  8-10：其他人

### 421
r=4  w=2  x=1
755 = rwxr-xr-x
644 = rw-r--r--
777 = 全权限（危险）

### 常用
文件 644，目录 755，脚本 755，私钥 600

### 目录的 x = 能进入，不只是执行
只有 r 没 x：看得到文件名，打不开

### chmod 两种写法
chmod 755 file     数字法
chmod +x file      符号法

## 踩坑
- ls -l 的 l 是小写字母，不是数字 1
- test / text 只差字母顺序，极易打错
- chmod 报 cannot access = 名字不对
- 解决：Tab 补全

## 重定向
> 覆盖写入（危险，会清空原文件）
>> 追加写入

## 管道
| 把左边命令的输出，交给右边命令处理
例：ls | grep ".txt" | wc -l

## 两个输出通道
1 = 标准输出，2 = 标准错误
命令 > out.txt 2>&1   两个都写进文件
命令 > /dev/null 2>&1 全部丢弃

## 常用组合
cat 文件 | grep "关键词"
cat 文件 | grep "关键词" | wc -l
cat 文件 | grep -v "404"   排除
