# Shared Terminal Bridge（十四）：终端输出不是日志——从 Shell 重绘到可靠任务结果

> **系列导航**：[系列目录](../README.md) · 上一篇：[第十三篇：让复杂命令原样到达](13-file-command-transport.md)

记录日期：2026-12-08，对应 STB v0.20.1，继续配套 STB-RDC v0.6.0。本篇讨论任务结果的文本提取，不改变命令传输协议、执行授权或人工中断规则。

## 一、同一条命令，为什么看到了两个结果

第十三篇里，我已经把复杂命令传输收敛为本机一次性文件，并用摘要核对原文。那一轮终端仍有少量回显噪声，但短结果能辨认，我没有为它引入复杂处理。

随后一次生产升级前检查暴露了更实质的问题。我让 ChatGPT 通过 STB-RDC 在 it-ops-dev 执行无副作用的 `echo READY_OK_2026`，任务返回 COMPLETED，但结果片段只有：

```text
eecho READY_OK_2026echo

SharpbaiPro:IT网管 (master*) $
```

会话据此认为自动命令没有正常执行，停下了后续升级。但重新查看终端历史，命令下一行明明有正确的 `READY_OK_2026`。

我必须先分开两个问题：命令有没有执行，以及结果有没有被正确提取。这次不能再把回显当作几行无害的噪声，因为缺失的正文已经影响了模型的后续判断；也不能因为没读到结果就重新提交业务命令。

## 二、屏幕上的文字，不等于写给终端的字节

STB 面对两种数据：tmux 的画面快照，以及执行期间的有序原始输出。快照已经由 tmux 处理过终端指令，接近人看到的内容；原始输出则包含颜色、光标移动、擦除、终端模式和窗口标题。

Shell 语法高亮并不总是把命令打印一次。Zsh 可能先显示一个字符，退格，显示整条命令，再把光标移回前面，用不同颜色重画命令名，最后移回行尾。屏幕上只有一条命令，字节流里却有多次绘制。

如果只删除控制字符再拼接文字，就会把“同一位置被更新”变成“多份文字依次出现”。`eecho … echo` 正是这一类失真。

程序输出也一样：进度条先打印一行，再回到行首写入新值、擦去剩余行尾。日志式拼接保留全部字符，终端式处理保留覆盖后的画面。它们表达的不是同一件事。

## 三、真正吞掉结果的是标题结束符

我从旧任务保存的原始字节确认了此次直接原因：Zsh 在命令前后更新标题，既使用 OSC 标题，也使用 tmux 支持的 ESC k 标题，结束边界中包含 ST（ESC 加反斜杠）。

旧清理规则对标题的一种匹配过宽，可能从前一个标题开始，一直跨到后一个标题结束。真实的 `READY_OK_2026` 位于两次标题更新之间，也被当作控制内容删除了。ESC k 标题中的命令名又没有被正确隐藏，留下额外的 echo 字样。

因此这次有两个叠加问题：光标重绘被平铺成重复文字；标题处理跨边界吞掉了真实结果。目标命令、file 模式和 RDC 参数传递都不是此次故障点。

## 四、结果先还原，状态仍看原始事件

修复没有重写任务状态机。我在结果展示路径增加一个有界文本渲染模块，处理回车覆盖、退格、相对与绝对光标移动、擦行及标题边界，再进入既有回显提取和输出预算。

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
  A["tmux 原始有序事件<br>输出字节 + 事件序号"] --> B["原始控制路径<br>提示符、分页、人工中断"]
  A --> C["任务展示路径<br>有界重放光标与覆盖"]
  C --> D["逐个识别标题结束符<br>标题不吞掉真实结果"]
  D --> E["回显边界 + 输出预算"]
  E --> F["output_excerpt<br>给模型阅读的结果"]
  B --> G["既有任务状态机<br>授权、完成、撤权"]
  classDef raw fill:#e6f0ff,stroke:#4876ab,color:#15283d
  classDef view fill:#e6f5eb,stroke:#42835a,color:#193a26
  class A,B,G raw
  class C,D,E,F view
```

![同一份有序输出分为原始控制路径和任务展示路径，渲染后的文字不成为新的完成信号](../assets/article14/14-ordered-output-view.png)

[Mermaid 源文件](https://github.com/sharpbai/notion-assets/blob/main/tech/shared-terminal-bridge/14-ordered-output-view.mmd) · [SVG](https://raw.githubusercontent.com/sharpbai/notion-assets/main/tech/shared-terminal-bridge/14-ordered-output-view.svg) · [PNG](https://raw.githubusercontent.com/sharpbai/notion-assets/main/tech/shared-terminal-bridge/14-ordered-output-view.png)

例如，程序输出“loading 100%”，回到行首写入 OK，再擦除行尾，结果应是 OK，而不是 loading 100%OK。标题按各自结束边界识别，不进入正文，也不能跨过中间真实输出。

| 用途 | 数据与规则 |
| --- | --- |
| 模型阅读的 output_excerpt | 有界渲染后的文字，再做回显边界和预算处理 |
| 完成与提示符返回判断 | 原始有序输出，沿用既有规则 |
| 分页器判断 | 原始事件与既有证据 |
| 人工 Ctrl+C 的先后关系 | 原始事件序号及执行阶段 |
| 授权、去重与撤权 | 原有 Core 状态机 |

这不是完整 TUI 终端模拟器，也没有给模型增加新参数。已由 tmux 渲染的 context 快照不重复处理。模块只为当前保留的有界任务尾部产生可读文字，不恢复已经截掉的旧内容。

我也没有用事后抓屏代替有序数据。抓屏可能已经包含后续人工输入，不能反过来改变前面任务的事件顺序。这次只调整结果视图，不把“整理后的文字看起来像提示符”增加为新的完成依据。

## 五、用失败原文和真实终端共同验证

第一层是回放真实故障任务保存的原始字节。修复后，同一份数据不再得到异常拼接，恢复出独立的 `READY_OK_2026` 和提示符。这一步直接覆盖实际触发条件。

第二层是自动回归：回车和退格覆盖、CSI 光标移动及擦行、颜色、OSC 与 ESC k 标题、中文及组合字符、分段控制序列，以及真实重复输出不能被全局去重。事件回归继续检查人工 Ctrl+C 在提示符返回前后的区别，不让结果渲染改变撤权顺序。

第三层在隔离 tmux server 中运行 Bash 和 Zsh。Zsh fixture 的 preexec/precmd 主动发送 ST 结束的标题，复现此次边界；同时验证普通 echo、进度覆盖、光标上移重绘和正常完成。全部 17 项宿主机 tmux 回归通过，默认测试共 214 项，其中 13 项依赖相关跳过。

最后，在确认没有执行中的受管任务后，我备份状态、重启 Bridge，并在原 it-ops-dev 会话重新执行同一条 echo。终端进程保持不变，任务返回 COMPLETED / FINISHED，结果包含正确独立行，耗时 495 ms。没有重跑升级业务命令，也没有清除旧任务历史。STB v0.20.1 将这次修复固化为补丁版本，Adapter 的接口与版本不变。

## 我从这次故障保留的判断

第十三篇区分了命令生成、传输和目标执行；这次还要把“结果展示”单独拿出来。终端历史正常，不代表模型得到的摘录正常；任务返回 COMPLETED，也不代表业务结果已核对正确。

我仍然不追求把终端包装成一个重型的新界面。但当简化处理已经删除真实证据，就必须修复它的语义，而不只是再加一条“忽略乱码”的提示词。严格处理边界的目的，是让模型能够读到足够可靠的结果，把注意力留给判断下一步。

## 代码与后续阅读

- [STB v0.20.1](https://github.com/sharpbai/shared-terminal-bridge/releases/tag/v0.20.1)。
- [文本渲染实现](https://github.com/sharpbai/shared-terminal-bridge/blob/v0.20.1/bridge/terminal_text.py) · [上下文策略](https://github.com/sharpbai/shared-terminal-bridge/blob/v0.20.1/docs/reference/ai-context-policy.md) · [验收记录](https://github.com/sharpbai/shared-terminal-bridge/blob/v0.20.1/docs/validation/README.md)。
- [系列目录](../README.md) · [第十三篇：命令传输](13-file-command-transport.md)。
