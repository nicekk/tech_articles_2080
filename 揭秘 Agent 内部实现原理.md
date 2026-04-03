# 彻底扒一扒 Claude Code 的实现逻辑

Claude Code 是我见过的**最优雅、最完整**的 Agent 实现。

它并没有给自己设定太多逻辑，没有让自己和大模型耦合在一起。

它**没有固化工作流**，**没有设计决策树**替大模型判断。

它给模型提供了**工具、知识、上下文管理、权限边界**，然后退后一步，让大模型自由发挥。



Claude Code 的本质其实就是：

```txt
Claude Code = Loop 
            + 工具（bash，read，write，edit，grep，brower）
            + 渐进式加载 SKILL
            + 上下文压缩
            + 子 Agent
            + DAG 任务系统
            + 异步通信的 Agent Team
            + worktree 隔离 
            + 权限治理
```

这些就是 Claude Code 的全部架构。

这些组件并不是让大模型更加聪明了，大模型基于人类全部知识和代码训练而成，本身就足够聪明。

它们只是给大模型**双手、双眼和工作空间**，让它自由发挥。



当你超越代码，放眼到其他领域，其实模式是一样的。

比如：

```
农业 agent      = 模型 + 土壤/气象数据 + 灌溉控制 + 作物知识
制造业 agent    = 模型 + 产线传感器 + 质量控制 + 物流系统
教育 agent      = 模型 + 课程知识 + 学生进度 + 评估工具
```

每一个领域都有一个生态的循环。循环不变，工具在变，知识在变，权限在变。

学习这种模式，其实是在学习远超软件工程的模式，学习一种智能的、自动化的构建未来基础设施的模式。



如果用一个流程图来表示 Claude Code 的**核心逻辑**：

```
    User --> messages[] --> LLM --> response
                                      |
                            stop_reason == "tool_use"?
                           /                          \
                         yes                           no
                          |                             |
                    execute tools                    return text
                    append results
                    loop back -----------------> messages[]

```

解释一下：

1. 用户给大模型输入 prompt；
2. 大模型给出一个响应；
3. 如果响应的 stop_reason == `tool_use` ， 那么就执行 tools，将执行结果追加到用户的 prompt 之上，继续给大模型发送请求；
4. 大模型继续给出响应，直到 stop_reason != `tool_use` ， 也就是不再需要执行外部命令了，返回。
5. 结束循环。



我们可以用 python 来实现这个简单的循环。

```python
def agent_loop(messages: list):
    # 死循环
    while True:
        response = client.messages.create(
            model=MODEL, system=SYSTEM, messages=messages,
            tools=TOOLS, max_tokens=8000,
        )
        # 把大模型的输出作为下一轮的输入
        messages.append({"role": "assistant", "content": response.content})
        # 如果模型不再需要使用 tool，则这一轮结束
        if response.stop_reason != "tool_use":
            return
        # 如果模型需要使用 tool，则调用tool
        results = []
        for block in response.content:
            if block.type == "tool_use":
                print(f"\033[33m$ {block.input['command']}\033[0m")
                output = run_bash(block.input["command"])
                print(output[:200])
                # 将执行 tool 的结果追加到下一轮输入
                results.append({"type": "tool_result", "tool_use_id": block.id,
                                "content": output})
        messages.append({"role": "user", "content": results})


if __name__ == "__main__":
    history = []
    # 死循环，不断接收用户的输入
    while True:
        try:
            query = input("\033[36ms01 >> \033[0m")
        except (EOFError, KeyboardInterrupt):
            break
        if query.strip().lower() in ("q", "exit", ""):
            break
        history.append({"role": "user", "content": query})
        # 进入 agent loop
        agent_loop(history)
        # 大模型调用各种 tool，得到结果
        response_content = history[-1]["content"]
        if isinstance(response_content, list):
            for block in response_content:
                if hasattr(block, "text"):
                    print(block.text)
        print()
```



核心逻辑就区区 40 行代码，就实现了一个 agent ，甚至用它就可以做出一个简单的网页出来了。

我们来分析这个代码：

1. main 方法是一个**主循环，不断接收用户的输入**
2. 使用一个数组保存用户的所有输入和大模型的所有输出，**作为每次对话的上下文（context）**
3. 开始进入 **agent loop**
4. agent loop 也是一个死循环，循环退出条件为：**block.type != 'tool_use'**，意思是大模型可以直接给出结论，不需要使用工具了；
5. 如果需要使用外部工具，则**使用 bash 运行大模型给出的命令**，将使用 tool 的情况和tool的输出放到上下文中。
6. 如此往复，即为 **agent loop**，也相当于一个最简版本的 Claude Code



如果有需要，可以再此基础上加上更多的工具，SKILL，渐进式加载等等，逐步实现出一个 Claude Code 出来。

如果你有兴趣，可以访问这个 github 获取更多的信息：https://github.com/shareAI-lab/learn-claude-code

也可以看看这个，以一种更加原始的方式来实现：https://www.youtube.com/watch?v=GE0pFiFJTKo

