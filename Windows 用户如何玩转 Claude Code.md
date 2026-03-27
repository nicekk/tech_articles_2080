## Windows 用户如何玩转 Claude Code

Claude Code 在开发者圈子实在是太火了，它回归了原始，在终端中工作，帮助你写代码，做测试，并且还可以为它安装 skills ，扩展它的能力，可谓是无所不能了。

那么 windows 用户如何安装 claude code ，并且在 claude code 中使用其他可用的模型呢？

## 一、安装

这是 claude 的官方仓库地址：

```tex
https://github.com/anthropics/claude-code
```

我们使用 npm 的方式安装（windows的其他两个方式，尝试了不是特别好使）

前提是要先安装 nodejs，去 nodejs 官方网站：

```tex
https://nodejs.org/zh-cn/download
```

下载最新版本，一路点安装即可，安装后，验证是否安装成功：

```shell
node -v
```

然后安装 claude code：

```shell
npm install -g @anthropic-ai/claude-code
```

## 二、切换模型

安装之后，默认使用的是 anthropic 自家的模型，没有订阅是无法使用的。而 claude code 作为一款通用的工具，可以无缝对接其他国内模型，比如 deepseek 、智谱等模型。

为了避免手动修改配置文件的麻烦，我找到了一个开源项目，可以在UI界面上操作，就可以切换模型，地址在这里：

```tex
https://github.com/farion1231/cc-switch
```

使用这个工具，只需输入对应模型的 api-key，即可切换其他模型了，界面如下：

![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/image-20260327210206791.png)

点击右上方的➕号，选择你钟爱的模型，在下方输入 api-key（api key 只需要去对应供应商的后台，添加一个即可。）

![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/image-20260327210242159.png)

点击添加，然后重新启动 claude code 就可以使用了

![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/image-20260327210437904.png)
