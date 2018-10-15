Welcome to the temp wiki!
1.从node命令行中复制.node文件下载链接并在浏览器打开下载文件

https://github.com/sass/node-sass/releases/download/v3.13.0/win32-x64-46_binding.node
1
2.文件下载成功后，在命令行工具输入下面指令：

set SASS_BINARY_PATH=D:/WorkCode/win32-x64-46_binding.node //PATH=后面是的下载的.node所在的路径
1
设置SASS_BINARY_PATH环境变量，目的是告诉程序直接使用本地的.node文件，无需从网上下载

3.配置完成，从新输入指令：

npm i node-sass -D --verbose
1
接下来你就会发现node-sass安装成功。



npm rebuild node-sass