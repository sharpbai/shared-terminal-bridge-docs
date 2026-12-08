# Shared Terminal Bridge（十三）：让复杂命令原样到达——从多层转义到一次性文件

> **系列导航**：[系列目录](../README.md) · 上一篇：[第十二篇：任务接口与自发现](12-task-interface-and-discovery.md)

记录日期：2026-12-01，对应 STB v0.20.0 / STB-RDC v0.6.0。本篇记录我如何调整复杂命令的传输方式，以及两条真实调用路径暴露的边界；具体接口以运行中的 bootstrap、MCP schema 和项目参考文档为准。

## 一、能执行，不代表传递正确

第十二篇主要解决模型的机械编排：授权、提交和等待交给 Core，模型表达任务、读取结果。但即使调用步骤已经减少，另一个问题仍会反复出现：我想执行的命令，与目标终端收到的命令，是否还是同一份文本？

一次 awk 查询里，原本的 `$1`、`$2` 到达目标前就变成了空字段。另一类问题更隐蔽：命令仍能执行，但引号、反斜杠或字符串内容发生变化，结果已经不是原意。目标 Shell 的语法、启动 Adapter 的本机 Shell 引用、工具参数的 JSON 表示，叠在一起后，很难靠肉眼持续核对。

我开始把这件事拆成三个边界：命令生成是否正确、传输是否保持原文、目标环境是否成功执行。一个环节通过，不能证明另外两个也通过。

## 二、stdin 和 Base64 为什么都是阶段答案

最初，我把启动程序与输入数据分开：启动接收程序，取得 PID，再通过 stdin 输入请求。它避开了把复杂命令塞进外层启动字符串，但命令放在 JSON 中，仍需要处理 JSON 转义；RDC 的交互输入本身也经过结构化参数。工具调用次数和结果收集又带来额外协调。

后来我改用 Base64，让启动参数只搬运编码串。为了发现搬运时多空格、漏字符组等问题，又增加分段和摘要：每段由代码生成，接收端还原后核对原始字节的 SHA-256 前 16 位。

这能拒绝损坏的数据，却没有消除模型搬运长编码串的负担。后续我还遇到模型把 Base64 动态执行判断为高风险而拒绝继续。继续叠加说明、回验与补充调用，会把已经压低的编排成本重新加回来。

我没有把这些方案看成无效探索。它们分别解决了外层 Shell 提前解释、接收完整性和启动等待的问题，也逐步让我确认：传输应该尽量保持内容可读，并让确定性的代码处理摘要、校验和状态。

## 三、把原文留在本机，把短引用交给启动参数

最终采用的 file 模式很直接：复杂命令原文写入运行 CLI 的本机文件，启动时只传一个摘要引用。

文件名取原始 UTF-8 字节 SHA-256 的前 16 位小写十六进制字符，加 `.cmd`。目录由 bootstrap 返回，不让模型猜目录或手算摘要。命令保持非空、单行、无 ASCII 控制字符，最多 65536 个 UTF-8 字节；文件正文不添加尾随换行。

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 300}}}%%
flowchart TD
  A["Codex<br>本机代码准备原文"] --> C["本机一次性 UTF-8 文件<br>SHA-256 前 16 位作为引用"]
  B["ChatGPT<br>会话代码计算 + RDC write_file"] --> C
  C --> D["stb / stb-rdc run --file DIGEST16"]
  D --> E{"锁内校验摘要、格式、长度"}
  E -->|"失败"| F["保留文件，不提交"]
  E -->|"通过"| G{"删除文件成功？"}
  G -->|"否"| F
  G -->|"是"| H["Core 接收内存原文<br>授权、去重、任务状态机"]
  H --> I["共享 tmux：目标 Shell 执行"]
  I --> J["返回 job_id、状态与输出<br>结果不明先查原任务，不重放"]
  classDef client fill:#e6f0ff,stroke:#4876ab,color:#15283d
  classDef local fill:#e6f5eb,stroke:#42835a,color:#193a26
  classDef stop fill:#fff0e6,stroke:#b57545,color:#4d2b15
  class A,B client
  class C,D,E,G,H,I,J local
  class F stop
```

![复杂命令只在本机写入传输文件，校验并消费后由 Core 送入共享终端](../assets/article13/13-file-command-transport.png)

[Mermaid 源文件](https://github.com/sharpbai/notion-assets/blob/main/tech/shared-terminal-bridge/13-file-command-transport.mmd) · [SVG](https://raw.githubusercontent.com/sharpbai/notion-assets/main/tech/shared-terminal-bridge/13-file-command-transport.svg) · [PNG](https://raw.githubusercontent.com/sharpbai/notion-assets/main/tech/shared-terminal-bridge/13-file-command-transport.png)

我特别保留了一个边界：文件只存在于本机传输侧，不上传到 SSH 目标，不向目标注入脚本、marker 或控制文件，也不要求目标安装 Python。它最终进入 Core 的仍然是命令原文，由目标 Shell 正常解释。真正多行执行没有随这次调整开放。

### 消费顺序决定失败时能否安全处理

接收端在锁内读取文件，核对摘要、UTF-8、单行与长度边界，通过后先删除文件，再把内存中的同一份原文提交 Core。

| 情况 | 行为 |
| --- | --- |
| 摘要或格式不符 | 保留文件，不提交 |
| 删除失败 | 不提交 |
| 同一引用并发消费 | 最多一个调用成功消费 |
| 已消费后 Core 报错或响应丢失 | 查原进程或 job，不自动重建重提 |

我让 run 消费后删除文件，是为了缩短旧引用的生命周期，不是承诺跨崩溃恰好执行一次。CLI 在删除后、提交前退出，可能留下“文件已消失但命令未执行”的情况；不能只凭文件不存在判断任务成功。

同样，摘要只是内容引用，不是执行 ID。相同命令可以在新的明确任务中再次运行；请求防重放和任务身份继续由 Core 负责。换成文件也不会降低命令本身的风险，高风险操作仍要在对话中取得我的明确同意。

## 四、同一机制，适配两种客户端

Codex 在本机运行，可以按 STB bootstrap 的 Python 示例直接计算摘要并写入文件，再调用 `stb run SESSION --file DIGEST16`。示例用 raw 字符串保留命令的反斜杠，避免在准备文件时又增加一层普通字符串转义。

ChatGPT 则通过会话代码工具生成 path/content，再使用 RDC 原生 write_file 写入原文，随后一次启动 `stb-rdc run SESSION --file DIGEST16`。这里仍有工具参数自身的 JSON 表示，但目标命令不再被拼入启动 Shell。RDC 的文件写入是这一步传输的明确能力，不等于允许绕开 STB 任意修改目标文件。

两条 CLI 路径都在本机校验并消费文件，再把原文交给同一个 Core。Codex 的 MCP 路径本来就使用结构化 text，继续直接传递，不必为了统一外观强行绕到文件。

自发现也要提供完整路径。STB bootstrap 给本机命令模板、file 示例和结果分支；STB-RDC 给 ChatGPT 可直接使用的 RDC tool/arguments。通用授权和中断规则来自 Core，RDC 专属调用方式由 Adapter 解释。

还有两个身份必须分开：本机执行工具的进程句柄或 RDC PID，用于收集原调用；STB job_id，用于观察或中断目标任务。结果没有收齐就继续读原调用，不再发一次 run。模型不需要管理 lease、generation，也不主动生成 request_id。

## 五、一次失败测试揭示了传输能保证什么

我在 local-mac 用两条命令验证：先 pwd，再运行包含中文、空格、双引号、Windows 路径反斜杠和 `$HOME` 字面量的 Python 命令。

ChatGPT 经 RDC 的正式链路通过：原生 write_file 写入，`run --file` 提交，结果收集回到原 PID。正确命令的摘要为 `834df08331fe8022`，与 Core 命令指纹相符；任务完成后也复查了文件已不存在。

Codex 首轮却报了 Python SyntaxError。最容易下的结论是“file 仍然没解决转义”。但对照输入与提交记录，我发现 Codex 收到的命令已经多了反斜杠，收到文本和实际提交文本的摘要都是 `b74e62b8d86e6150`。

也就是说，STB 忠实传递了错误原文。它无法替我恢复复制前的意图。

我随后把可复制提示词改为两层代码块：外层四个反引号包住整段提示词，内层三个反引号标出待执行命令。Codex 再测时使用了正确摘要，结果通过。这个案例说明清楚的命令边界有用，但具体哪个复制或输入环节改变了原文仍未定位，不能把代码块当作逐字节正确的保证。

可复制的案例是：

````text
请使用 stb，在 local-mac 会话执行 pwd，再执行下面代码块中的命令，并确认输出正确：

```sh
python3 -c 'import json; print(json.dumps({"中文":"你好 世界","quote":"a\"b","path":"C:\\Temp\\demo","literal":"$HOME"},ensure_ascii=False))'
```
````

用于 ChatGPT 时，将开头改为“请通过 RDC 调用 stb-rdc”。提示词只描述目标和命令，让工具通过自己的入口发现调用方式，不把整套操作步骤复制进每一次任务。

预期 JSON 正文为：

```json
{"中文": "你好 世界", "quote": "a\"b", "path": "C:\\Temp\\demo", "literal": "$HOME"}
```

这个固定摘要只用于本例核对。正式调用必须由代码根据实际原文计算，不能照抄案例摘要。

## 六、可靠性与成本分别怎样验收

本次 ChatGPT 实测从第一条到最后一条 RDC 调用记录跨约 31 秒，共 9 次调用；RDC 工具处理时间累计约 0.86 秒。pwd 的 Core 任务耗时 326 ms，复杂命令 1316 ms，后者的 RDC 进程运行时间为 1.94 秒。

这些时间互相重叠，不能相加。其余间隔包含模型处理、网络和平台调度，不能全部归为推理。it-ops bootstrap 和工作区规则读取是正常前置步骤，也不是为了少一次调用就应绕开的成本。

这组任务与第十二篇的 DNS 查询不同，不能拿 31 秒和 25 秒直接算优化幅度。我更关注这次是否满足几个可核对条件：原文和摘要吻合、只提交一次、结果回收到原调用、正常完成且业务输出正确、消费后的文件不再存在。

自动回归还覆盖 Unicode 和特殊字符、非法摘要与格式、符号链接拒绝、删除失败、重复和并发消费，以及消费后报错不自动重建。发布时 STB 默认测试 205 项、其中 13 项跳过，Adapter 46 项，跨仓库 socket 2 项、宿主机隔离 tmux 16 项通过；两仓库 GitHub CI 通过。它们补充真实调用证据，不代替真实客户端验收。

终端回显仍有少量重复字符和折行。我暂时没有为它增加复杂清洗：短结果能可靠核对，还没有证据表明这些碎片是主要耗时。任务 COMPLETED 表示执行已返回，不能代替真实业务结果或可信退出码判断。

## 我最终保留的取舍

这轮没有找到一种让所有层都不需要表示或转义的魔法格式。我做的是缩短需要模型搬运和猜测的链路：启动参数只带短引用，文件保留可读原文，确定性的代码负责摘要与消费，Core 继续负责授权、去重和人工中断。

传输边界越清楚，排错时越容易回答三个不同的问题：模型准备的是不是我要的命令，工具有没有改写它，目标执行后又得到了什么。保持这三个问题可分别核对，比把所有失败都叫作“转义问题”更有帮助。

## 代码与后续阅读

- [STB v0.20.0](https://github.com/sharpbai/shared-terminal-bridge/releases/tag/v0.20.0) · [STB-RDC v0.6.0](https://github.com/sharpbai/shared-terminal-bridge-rdc/releases/tag/v0.6.0)。
- [命令传输与重试](https://github.com/sharpbai/shared-terminal-bridge/blob/v0.20.0/docs/reference/command-transport.md) · [验证记录](https://github.com/sharpbai/shared-terminal-bridge/blob/v0.20.0/docs/validation/README.md)。
- [系列目录](../README.md) · [第十二篇：任务接口与自发现](12-task-interface-and-discovery.md)。

后续一次 Shell 标题序列导致真实结果丢失的问题，见 [第十四篇：终端输出不是日志](14-terminal-output-rendering.md)。本篇对少量回显噪声的判断仅代表当时已观察的情况。
