HTTP 发展史

HTTP1.0 没有 connection: keep-alive；每次发送请求，就要连接一个 TCP

HTTP1.1 加了 connection: keep-alive，复用一个 TCP 连接

缺点是工作流程是 请求 - 响应，请求发出去等待响应，然后发送下一次请求。但是对同一个服务器，可以建立 6 个 TCP 连接，理论上，所以一次可以请求6个文件，如果把图片、js、css分别部署在10个服务器上，可以有60个文件同时下载

HTTP2.0 在同一个 TCP 连接上发送所有的 HTTP 请求

这些 HTTP 请求在同一个 TCP 连接上怎么区分？每个请求和它对应的响应被称为一个流（Stream），每一个 Stream 都有一个 ID