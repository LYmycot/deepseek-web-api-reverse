# 1.Open the network log.
Visit https://chat.deepseek.com/, turn on your internet connection, and start a casual conversation about anything.

Find the interface at https://chat.deepseek.com/api/v0/chat/completion,Analyze encryption parameters.

After testing, x-ds-pow-response contains encrypted content, x-hif-dliq is returned from the server at https://hif-dliq.deepseek.com/query, and x-hif-leim is returned from https://x-hif-leim.deepseek.com/query.


![](../../imgs/1.png 'deepseek-web-api-reverse') 
![](../../imgs/2.png 'deepseek-web-api-reverse') 


# 2.Use search to find the request headers.
![](../../imgs/3.png 'deepseek-web-api-reverse') 

# 3.After finding it, set a breakpoint.

![](../../imgs/4.png 'deepseek-web-api-reverse') 


# 4.After triggering the breakpoint, examine the previous stack trace.

![](../../imgs/5.png 'deepseek-web-api-reverse') 

# 5.Output it to the console.

![](../../imgs/6.png 'deepseek-web-api-reverse') 

# 6.Generation Logic
Find the method responsible for generating the request headers.

The generation logic involves using the browser's `btoa()` function to encode the values inside `e.request.challengeResponse` and `e0` into Base64.

Here, `e0` refers to the path "/api/v0/chat/completion", and `e.request.challengeResponse` is the computed response object.

The generation logic for `e.request.challengeResponse` is as follows: the server sends you a POW token that needs to be computed. This is delivered via the endpoint `/api/v0/chat/create_pow_challenge`, which provides the raw, uncomputed value.
![](../../imgs/7.png 'deepseek-web-api-reverse') 

After computation

![](../../imgs/8.png 'deepseek-web-api-reverse') 

Where `answer` is the computed value.  
Next, we will locate where `answer` is generated.

By tracing the call stack, we find that the return value containing the computed result is returned from the method `this.doSolveChallenge(e, this.getTracker());`. We then proceed to step into the internal logic of this method.


![](../../imgs/9.png 'deepseek-web-api-reverse') 
![](../../imgs/10.png 'deepseek-web-api-reverse') 

# 7.After the request is executed, a subsequent request is sent to retrieve the method for computation.

![](../../imgs/11.png 'deepseek-web-api-reverse') 

After checking the network, four additional requests have appeared.

![](../../imgs/12.png 'deepseek-web-api-reverse') 

By entering the launcher via /chat/static/sha3_wasm_bg.7b9ca65ddd.wasm, we proceed to the 33614.js file.

![](../../imgs/13.png 'deepseek-web-api-reverse') 

# 8.Breakpoint Analysis

![](../../imgs/14.png 'deepseek-web-api-reverse') 


At the point where `a` is assigned, the computed result is obtained.  
`a` is the value derived from a method within the `.wasm` file.

Analysis of the execution logic:  
A `.wasm` file was downloaded and loaded into the runtime environment. The computation required to generate the answer is performed using methods defined inside this WebAssembly module. The final result (`answer`) is obtained by executing these native-level computational functions within the WASM binary.

# 9.Copy the link from the network and paste it into the search bar to download the file.
![](../../imgs/15.png 'deepseek-web-api-reverse') 

# 10.Next is local implementation.

After copying the webpage's source code, modify the logic for loading the WASM file to retrieve it from a local file instead.

# 11. JavaScript Part
![](../../imgs/16.png 'deepseek-web-api-reverse') 
![](../../imgs/17.png 'deepseek-web-api-reverse') 

After the computation, add a Base64 encoding method to generate the final `x-ds-pow-response`. Then print the result.


![](../../imgs/18.png 'deepseek-web-api-reverse') 


# 12. Python Part

![](../../imgs/19.png 'deepseek-web-api-reverse') 
![](../../imgs/20.png 'deepseek-web-api-reverse') 


Here, `chat_session_id` refers to the conversation ID, and `parent_message_id` refers to the message round within the conversation.

# 13. Request

![](../../imgs/21.png 'deepseek-web-api-reverse') 

