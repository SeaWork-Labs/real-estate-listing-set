---
name: real-estate-listing-set
description: "房源上架套图是借助 AI 按已经写好的户型说明，给每个房间做成一张挂牌静帧。客厅图、卧室图、户型挂牌图和房源上架图都按同一套户型说明出。"
---

# 房源上架套图·房源挂牌静帧套

按卖家已经写好的户型说明，为每个房间做成一张挂牌静帧。交付 4 到 8 张。每张各自成文件。

## 适用范围与相邻路线

卖家要用已写户型说明和点名的房间做短挂牌静帧时，使用本 Skill。

讲房视频转到
`listing-room-video-pack`。办公楼层一镜转到
`office-floor-tour`。商品上架套图转到
`ecommerce-listing-image-set`。不要到公开帖子里补缺失地址。

## 收集已确认事实

硬输入是：

- 至少一个点名的房源；
- 卖家已经写好的户型事实（房间名、户型行、以及他们已写的面积）；
- 这包要几张，或允许使用默认 4 张。

复用对话里已有的品牌配色、投放位置、语言和必须保留项。只补问缺失的硬输入。4 到 8 以外的数量也能做：确认该规模和实时费用。

不要编造地址、房价、面积、学区或人脸。房间照片是视觉参考，不是缺失挂牌事实的来源。拿到文件不等于同意。

查看每张可选静帧。记录 MIME 类型、宽、高、画幅、字节大小和是否有 alpha 通道。本地文件检查后，只通过随包客户端上传
（`scripts/mcp_client.py` / `beatra.assets.upload`）。保留返回的产物编号。绝不要把本地路径传给 `beatra.images.generate` 或
`beatra.images.edit`。

## 先做免费套图清单

任何付费出图前，先写带标签的挂牌静帧清单。卖家没有另报 4 到 8 之间的数量时，默认四个房间。每条记下房间、由已写户型说明写出的印刷行、语言、版式、画幅，以及可选参考图的角色。

这份清单就是免费可见结果。规划不是批准。

安全默认：

- 每个房间一次 `beatra.images.generate`；
- `model: "auto"`，`count: 1`；
- 画幅 `{"type":"preset","tier":"2K","aspect":"1:1"}`，除非卖家点名了别的投放面；
- 仅在卖家接受某张卡并要求局部修正时使用 `beatra.images.edit`，把已接受的图放在 `images[0]`。

## 确认一次，按房间出图

规划不收费。第一笔计费调用前，读取 `beatra.models.list`，能力为 `text_to_image`：

```json
{"capability": "text_to_image"}
```

出示一张当前生产卡并等待：

1. 做什么 — 每个点名的房间一张挂牌静帧
   （`beatra.images.generate`）。
2. 积分 — 刚读到的 `text_to_image` 价格乘以房间数。不要复用记忆中的数字。
3. 几笔 — 每个房间卡片一次付费调用。不要把多个房间塞进同一个 `count`。
4. 身份 — 每张卡一个新的不透明 `client_request_id`。
5. 若停在这里 — 带标签的套图清单仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

只通过随包 `scripts/mcp_client.py` 提交一次。用
`beatra.tasks.get` 轮询。交付实际字节和
`billing.net_charged_credits`。不要承诺预估就是最终扣费。

批准后每个房间只提交一次。同一连接上同时进行的生成任务不超过两个。

之后的局部修正是新的付费工作。先读当前的 `image_edit` 卡片。另出示一张六字段修正卡。使用新的
`client_request_id`。

## 审图、交付与恢复

对照已确认户型说明核对印刷行。只报告宿主实际看得见的文字。把生成的小字当作审阅项，不当作认证挂牌声明。

按房间顺序交付静帧、套图清单、观察到的尺寸和格式、任务标识、解析后的模型，以及返回的
`billing.net_charged_credits`。

拿到 `task_id` 后轮询该任务。创建响应丢失时，先用 `beatra.tasks.list` 搜索，再用
`beatra.tasks.get` 核对，然后再重放。只有参数逐字节相同才能复用原标识。房间、户型行、画幅、模型或提示词变了就是新卡和新标识。只有卖家要求时才取消。

## 执行

每个远程 Beatra 操作都只通过本包随附的
`scripts/mcp_client.py` 调用。把 MCP 工具名放在 `call` 后面，并向标准输入发送一个 JSON 对象。

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "text_to_image"}
```

```text
printf '%s' '{"prompt":"Create the approved listing still for the named room. Print only the confirmed layout lines.","model":"auto","count":1,"canvas":{"type":"preset","tier":"2K","aspect":"1:1"},"client_request_id":"opaque-listing-room-01"}' | python3 scripts/mcp_client.py call beatra.images.generate
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅的参考

- 事实表、载荷、确认、轮询、恢复和审图，读
  挂牌静帧工作流（references/workflow.md）。
- 授权和非计费注册步骤，读
  安装与认证（references/installation-and-auth.md）
  和 安装注册（references/installation-registration.md）。
- 共用的任务、计费和连接细节，读 任务与结果（references/tasks-and-results.md）、计费、错误与恢复（references/billing-errors-and-recovery.md） 和 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除时读 卸载与断开（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
