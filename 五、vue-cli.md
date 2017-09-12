## 一、安装vue-cli
- 安装vue-cli的前提是你已经安装了npm，安装npm你可以直接下载node的安装包进行安装。你可以在命令行工具里输入npm -v  检测你是否安装了npm和版本情况。出现版本号说明你已经安装了npm和node
- 下载地址：http://nodejs.cn/download/
- npm没有问题，接下来我们可以用npm 命令安装vue-cli了，在命令行输入下面的命令：

- `npm install vue-cli -g`

- -g :代表全局安装。如果你安装时报错，一般是网络问题，你可以尝试用cnpm来进行安装。安装完成后，可以用vue -V来进行查看 vue-cli的版本号。注意这里的V是大写的。
- 如果vue -V的命令管用了，说明已经顺利的把vue-cli安装到我们的计算机里了。

## 二、初始化项目
- 我们用vue init命令来初始化项目，具体看一下这条命令的使用方法。

`$ vue init <template-name> <project-name>`

- init：表示我要用vue-cli来初始化项目