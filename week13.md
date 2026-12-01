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
