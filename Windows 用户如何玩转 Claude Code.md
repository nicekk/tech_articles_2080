---
theme: aurora-glass
themeName: "极光玻璃"
title: "Windows 用户如何玩转 Claude Code"
---

最近在开发者圈子里，有一个工具火得不得了——**Claude Code**！它回归了最原始的终端，帮你写代码、做测试，还能安装各种 skills 扩展能力，简直是个“终端里的全能助手”。

但很多 Windows 用户可能觉得：“这工具是不是更适合 Mac 或 Linux？” 别担心！今天我就带你一步步在 Windows 上安装 Claude Code，并且教你怎么切换成国内可用的模型，让你也能愉快地玩转这个强大的开发工具。

## 一、认识 Claude Code

Claude Code 是 Anthropic 公司推出的命令行 AI 助手（官方仓库：[claude-code](https://github.com/anthropics/claude-code)），它直接在终端里工作，可以：
- **帮你写代码**：描述需求，它就能生成对应的函数、类甚至整个模块
- **做代码审查**：提交前让它看看有没有潜在问题
- **运行测试**：自动化测试执行和结果分析
- **扩展技能**：通过安装 skills，让它能做更多事情（比如管理数据库、部署应用等）

---

## 二、安装前的准备：Node.js

Claude Code 可以通过多种方式安装，但在 Windows 上最稳定、最简单的方式是使用 **npm**（Node.js 的包管理器）。所以我们需要先安装 Node.js。

### 1. 下载 Node.js
访问 Node.js 官方网站（中文版）：

```tex
https://nodejs.org/zh-cn/download
```

选择最新的稳定版本下载。Windows 用户直接下载 `.msi` 安装包就好。

### 2. 安装 Node.js
下载后双击安装包，一路“下一步”就可以了。安装过程中记得勾选“Add to PATH”选项，这样系统才能识别 `node` 和 `npm` 命令。

### 3. 验证安装
安装完成后，打开终端（PowerShell 或 CMD），输入以下命令检查是否安装成功：

```shell
node -v
```

---

## 三、安装 Claude Code

Node.js 装好后，安装 Claude Code 就非常简单了。在终端里输入一条命令：

```shell
npm install -g @anthropic-ai/claude-code
```

这个命令做了两件事：
- `npm install -g`：全局安装一个包
- `@anthropic-ai/claude-code`：Claude Code 的官方包名

安装过程可能需要几分钟，耐心等待一下。安装完成后，你可以验证一下：

```shell
claude --version
```

如果看到版本号输出，说明安装成功！现在直接在终端输入 `claude` 就可以启动 Claude Code 了。

> **为什么选择 npm 安装？**
> 我尝试过 Windows 的其他安装方式（比如直接下载二进制文件），但 npm 方式最稳定，而且更新方便。后面如果想升级 Claude Code，只需要再运行一次 `npm install -g @anthropic-ai/claude-code` 就行。

---

## 四、切换国内模型

安装好 Claude Code 后，你可能会发现默认用的是 Anthropic 自家的模型（比如 Claude 4.5 Sonnet）。这些模型虽然强大，但需要订阅才能使用。不过别担心，Claude Code 设计得很开放，可以无缝对接国内的各种模型，比如 DeepSeek、智谱等。

### 为什么需要切换模型？
- **免费使用**：国内很多模型提供免费的 API 额度
- **速度更快**：国内服务器响应速度更优
- **符合需求**：中文理解和支持可能更好

### 使用 cc-switch 轻松切换
手动修改配置文件太麻烦，我找到了一个超好用的开源工具：**cc-switch**。它提供了一个直观的界面，点点鼠标就能切换模型。

项目地址在这里：

```tex
https://github.com/farion1231/cc-switch
```

### 使用步骤

1. **打开 cc-switch**


   下载并运行 cc-switch 后，你会看到这样一个清爽的界面：

   ![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/image-20260327210206791.png)

3. **添加模型**


   点击右上方的 **➕** 号，选择你喜欢的模型（DeepSeek、智谱、通义千问等都支持）。

5. **输入 API Key**


   在下方输入对应的 API Key。获取 API Key 很简单：
   - 去对应模型供应商的官网注册账号
   - 在控制台找到“API Key”或“密钥管理”
   - 创建一个新的 Key 并复制过来

   ![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/image-20260327210242159.png)

7. **保存并重启**
   点击“添加”按钮，然后**重启 Claude Code**，新的模型就生效了！

   ![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/image-20260327210437904.png)

> **模型推荐**：
> - **DeepSeek**：免费额度充足，代码能力强
> - **智谱 GLM**：中文理解优秀，适合国内项目

---

## 五、总结

Claude Code 为开发者打开了一扇新的大门——在熟悉的终端环境里，就能享受 AI 辅助编程的便利。

大家可以去寻找更加优质的 skills，比如 superpower，帮助你更加优质的提升代码质量，也可以去探索 claude code 的其他功能，像 agent teams，task 等，帮助你提升开发效率。 
