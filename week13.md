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
