# 1. 打开网络日志  
访问 [https://chat.deepseek.com/](https://chat.deepseek.com/)，开启你的网络连接，并随意与AI进行一段对话。

在开发者工具中找到接口地址：`https://chat.deepseek.com/api/v0/chat/completion`，分析其加密参数。

经过测试发现，`x-ds-pow-response` 包含加密内容；`x-hif-dliq` 来自服务器端接口 `https://hif-dliq.deepseek.com/query`，而 `x-hif-leim` 则来自 `https://x-hif-leim.deepseek.com/query`。

![](../../imgs/1.png 'deepseek-web-api-reverse')  
![](../../imgs/2.png 'deepseek-web-api-reverse')  

---

# 2. 使用搜索功能查找请求头  
![](../../imgs/3.png 'deepseek-web-api-reverse')  

---

# 3. 找到目标后设置断点  
![](../../imgs/4.png 'deepseek-web-api-reverse')  

---

# 4. 触发断点后，查看之前的调用栈  
![](../../imgs/5.png 'deepseek-web-api-reverse')  

---

# 5. 将结果输出到控制台  
![](../../imgs/6.png 'deepseek-web-api-reverse')  

---

# 6. 生成逻辑分析  
定位负责生成请求头的方法。

生成逻辑如下：使用浏览器的 `btoa()` 函数，将 `e.request.challengeResponse` 和 `e0` 中的值进行 Base64 编码。

其中：
- `e0` 指的是路径 `/api/v0/chat/completion`
- `e.request.challengeResponse` 是计算得到的响应对象

对于 `e.request.challengeResponse` 的生成逻辑是：服务器会下发一个需要计算的 POW Token，该数据通过 `/api/v0/chat/create_pow_challenge` 接口返回，提供未计算的原始值。

![](../../imgs/7.png 'deepseek-web-api-reverse')  

计算完成后：

![](../../imgs/8.png 'deepseek-web-api-reverse')  

其中 `answer` 即为计算出的结果。

接下来我们需定位 `answer` 的生成位置。

通过追踪调用栈，发现包含计算结果的返回值来自方法 `this.doSolveChallenge(e, this.getTracker());`。随后我们进入该方法的内部逻辑进行分析。

![](../../imgs/9.png 'deepseek-web-api-reverse')  
![](../../imgs/10.png 'deepseek-web-api-reverse')  

---

# 7. 请求执行后，后续发送请求以获取计算方法  
![](../../imgs/11.png 'deepseek-web-api-reverse')  

检查网络请求后，发现新增了四个额外请求。

![](../../imgs/12.png 'deepseek-web-api-reverse')  

通过 `/chat/static/sha3_wasm_bg.7b9ca65ddd.wasm` 启动器进入，跳转至 `33614.js` 文件。

![](../../imgs/13.png 'deepseek-web-api-reverse')  

---

# 8. 断点分析  
![](../../imgs/14.png 'deepseek-web-api-reverse')  

在变量 `a` 被赋值的位置，得到了计算结果。  
`a` 是从 `.wasm` 文件内部方法中得出的值。

执行逻辑分析：  
一个 `.wasm` 文件被下载并加载到运行时环境中。生成答案所需的计算，是通过该 WebAssembly 模块内部定义的方法完成的。最终结果（即 `answer`）是通过在 WASM 二进制文件中执行这些原生级计算函数获得的。

---

# 9. 复制网络中的链接，粘贴到搜索栏中下载文件  
![](../../imgs/15.png 'deepseek-web-api-reverse')  

---

# 10. 接下来是本地实现  
复制网页源码后，修改加载 WASM 文件的逻辑，改为从本地文件读取。

---

# 11. JavaScript 部分  
![](../../imgs/16.png 'deepseek-web-api-reverse')  
![](../../imgs/17.png 'deepseek-web-api-reverse')  

计算完成后，添加 Base64 编码逻辑，生成最终的 `x-ds-pow-response`，并打印结果。

![](../../imgs/18.png 'deepseek-web-api-reverse')  

---

# 12. Python 部分  
![](../../imgs/19.png 'deepseek-web-api-reverse')  
![](../../imgs/20.png 'deepseek-web-api-reverse')  

其中：
- `chat_session_id` 表示对话会话 ID
- `parent_message_id` 表示对话轮次中的上一条消息 ID

---

# 13. 发起请求  
![](../../imgs/21.png 'deepseek-web-api-reverse')  

---

