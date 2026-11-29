# 周报

## 第 11 周（11/16–11/22）

**做了什么**
- 搞懂了 HTTP 请求的四个部分：方法、URL、Header、Body
- 用 curl 发了 GET / POST 请求，用 -v 看了 DNS→TCP→TLS→请求→响应 全过程
- 学了 GET/POST、404/500、Cookie、Content-Type
- 小测 64 分，三个「不知道」已经补上

**证据**
- week11.md（实验记录、总结、预习）
- commands.md（命令本）
- 11 次提交

**一个问题**
- Session 和 Cookie 到底怎么配合？服务器怎么凭一个字符串就认出我？

**下周一件事**
- 搞清 Session 存在哪、服务器怎么用它认人

- ## 第 12 周（11/23–11/29）

**做了什么**
- 搞懂 Cookie 与 Session：Cookie 是钥匙，Session 是服务端的档案
- 做了 Set-Cookie 往返实验，看到 Cookie 存成 cookies.txt
- 学了会话劫持、会话固定、越权、XSS 基础
- 实验：删 SESSDATA 会掉登录态；B站登录后会换新 ID（有防固定）
- 小测 67 分

**证据**
- week12.md
- wrong.md（错题订正）
- 提交记录

**一个问题**
- 会话 ID 被偷之后，服务端除了「超时」还有什么办法及时发现？

**下周一件事**
- 把 Linux 20 个常用命令练熟
