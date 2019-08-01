![screeps 系列教程](https://upload-images.jianshu.io/upload_images/13523736-cc180001f08ff5c6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果你刚完成了教学，兴致勃勃的打算开始殖民地建设之旅，或者是被游戏里自带的代码编辑器虐到不能自已。那么这篇文章就是你需要的，本篇文章将介绍如何使用更好的编辑器来编辑代码，以及如何添加代码补全。

# 使用VSCode及游戏客户端进行开发

VSCode 是一个非常轻量级的代码编辑器，只有几十 M 的体积，而且完全免费，一秒下载，两秒安装，非常适合用来 ~~玩游戏~~ 写代码。当然如果你想使用其他 IDE 的话也可以，继续阅读即可，下文中大部分内容都可以脱离 VSCode 独立进行。

首先点击这里来下载 VSCode：[vscode 官方下载地址](https://code.visualstudio.com/) ，下载完成后直接安装，然后打开即可，如下图：

![VSCode](https://upload-images.jianshu.io/upload_images/13523736-72e227db562721ee.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

然后打开游戏，我们来获取我们写的代码的存放位置。只需要点击`Script`标签下方的`Open local folder`即可打开存放游戏的文件夹。

![打开本地文件夹](https://upload-images.jianshu.io/upload_images/13523736-0b4625df966de8fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

不仅打开文件管理器窗口，游戏内也会弹出存放代码的目录，把这个目录在 VScode 中打开即可。

![代码存放目录](https://upload-images.jianshu.io/upload_images/13523736-fd474b186033cae3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果还有什么不明白的话可以参考下面这个 gif ：

![使用ide编辑代码.gif](https://upload-images.jianshu.io/upload_images/13523736-9441b7ecbe774874.gif?imageMogr2/auto-orient/strip)

在 VSCode 中打开之后无论是保存代码、新建文件还是删除文件，都会立刻同步到游戏里来。ok，接下来我们添加下自动补全。

# 添加自动补全

由于 vscode 并没有内置对 screeps 的代码补全，所以我们需要手动进行添加。在正式动手前，我们要了解如下几个概念：

|概念|介绍|
|:-:|:-:|
**nodejs**|`js`的“本地”版本，有了`nodejs`之后你就可以脱离浏览器在本地执行`js`代码了。
**npm**| nodejs 的第三方包管理器，世界上有很多人在开发属于 nodejs 的插件，你可以用`npm`来下载使用他们，安装 nodejs 时会自带`npm`。
**@typs**|`@types`是 TypeScript 的声明文件。vscode 可以使用这个文件来提供自动补全支持，可以通过 npm 来下载`@types`文件。

了解了这些之后我们就可以添加自动补全了，先通过 [nodejs - 官方下载](https://nodejs.org/zh-cn/) 来下载安装 nodejs。安装完成后执行如下命令给 npm 换国内源：

```
npm config set registry https://registry.npm.taobao.org
```

然后 **打开游戏代码存放目录，执行如下命令安装声明文件** ：

```
npm install @types/screeps @types/lodash@3.10.1
```

安装完成之后再打开 vscode 尝试一下，是不是已经有了自动补全了呢。按照惯例，接下来是 gif 版本：

![自动补全.gif](https://upload-images.jianshu.io/upload_images/13523736-47911592ef8305de.gif?imageMogr2/auto-orient/strip)

# 总结

本文介绍了如何使用 vscode 进行开发，并通过安装`screeps`和`lodash`的`types`文件来实现了代码的自动补全。如果你对如何脱离游戏客户端进行开发感兴趣的话，可以点击这篇文章了解详情：[screeps 配置无需游戏客户端的开发环境](https://www.jianshu.com/p/ecfe39853306)
