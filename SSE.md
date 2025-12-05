### Server-Sent Events
```txt
   严格地说，HTTP协议无法做到服务器主动推送信息，变通实现方式是服务器向客户端声明，接下来要发送的是流信息。
所以服务器向浏览器发送的SSE数据，必须是UTF-8编码的文本，具有如下的HTTP头信息。
```
HTTP响应头声明定义：
```http
Content-Type: text/event-stream   声明事件流类型
Cache-Control: no-cache           禁用缓存确保实时性
Connection: keep-alive            保持长连接
```

<img alt="image" src="https://github.com/user-attachments/assets/29ccdfb1-f329-46d8-a025-4d17e85f9751" />


### 协议编码规范
每次发送信息，由若干个Message组成，每个Message之间用\n\n分隔。（注意Message协议定义)

```txt
Message 格式定义
-------------------
[field]: value\n
[field]: value\n
[field]: value\n

field: {data, event, id, retry}
```
示例
```txt
< HTTP/1.1 200 OK
< Date: Thu, 27 Feb 2025 07:08:10 GMT
< Content-Type: text/event-stream
< Transfer-Encoding: chunked
< Connection: keep-alive
< Cache-Control: no-cache
< 
id:1
event:response
data:{"qid":5061005591,"aid":5061005592}

id:2
event:msg
data:{"source":"xx","data":{}}

id:3
event:msg
data:{"source":"xx","data":{}}

id:4
event:msg
data:{"source":"xx","data":{}}

.....

id:455
event:msg
data:{"source":"xx","data":{}}

event:command
data:{"command":"xxx","data":{}}

id:456
event:close
data:<nil>
```
自定义业务数据分别在**event**和**data**字段中设计结构规范


### 参考文献
[Server-Sent Events 教程](https://www.ruanyifeng.com/blog/2017/05/server-sent_events.html)
