* [WebRTC](https://caniuse.com/#search=webrtc) 其实是一个开放标准，在浏览器里面可以直接做视频聊天或语音聊天。目前的浏览器支持情况也是十分好的，包括最新的 iOS 11。WebRTC 能够做端到端的通信，也就能实现P2P技术（例如：[Serverless CDN](https://www.peer5.com/)）
* WebGL 支持3D ，在此基础上有ar.js、three.js 开发库， 可以比较高效的写出 3D 程序。WebRTC 可以调取摄像头，摄像头结合3D就能做出AR和VR效果。https://aframe.io 是火狐开发的专门做 AR/ VR 的框架。

    这里有一些其他的 AR / VR 方面的参考资源：  
    https://github.com/jeromeetienne/ar.js  
    https://webxr.io/webar-playground/app/  
    https://webvr.info/
* 大型3D游戏，它主要用的技术：  
    一是WebGL，通过 GPU 加速，能快速渲染 3D 图形；      
    二是WebAssembly 将原生代码编译成 JS。比如：asm.js库（通过 Emscripten 编译器，把普通的 C++ 代码编译成 JS 的子集 asm.js，性能能够达到 C++ 原生代码本地速度的 50% ，后来Google、Mozilla、Apple、Microsoft等几家大公司又一起制定了WebAssembly标准，更进一步提升了性能，也得到更多浏览器的支持）  
    三是Webwokers并发技术，解决JS单线程执行的问题
* 接口用[RAP](http://rapapi.org/)来管理，前端自己用[JSONServer](https://github.com/typicode/json-server)模拟数据，跨域问题用CORS（Access-Control-Allow-Origin）解决