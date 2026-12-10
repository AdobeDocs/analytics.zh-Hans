---
title: 比较不同的机器人排除法
description: 比较用于排除机器人的不同方法
exl-id: c54ba98a-b396-479e-bfe8-dc6211b26f61
role: Admin
feature: Bot Removal
TQID: 'https://experienceleague.adobe.com/lbb7D0NNvtqw-65JRgT-K7I1k0lBw2ekfcoOTAmbQi0'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 39%
---
# 比较不同的机器人排除法

下表显示了用于排除机器人的不同方法以及它们之间的对比情况。

| 方法 | 机器人规则 | 按 IP 地址排除 | 客户属性 | 分段 | 第三方评分 + 区段 | Edge Network机器人分数+分段 | 在运行时禁止对机器人的服务器调用 | 自定义 DB VISTA 规则 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **用于排除数据的方法的描述** | 根据用户代理、IP地址或IP地址范围排除 | IP 地址 | 客户属性中的标记，用于将ECID标识为机器人 | Analytics区段中的标准，用于根据机器人行为识别已知机器人 | 第三方（如[Perimeter X](https://www.perimeterx.com)或[Akamai Bot Manager](https://www.akamai.com/us/en/products/security/bot-manager.jsp)）为每个页面视图分配一个分数，用于指示它是机器人的可能性。 分数将被发送到 Analytics 中，并且区段可用于根据分数筛选数据。 | 数据流机器人检测为通过Edge Network发送的每个事件添加一个机器人分数。 处理规则会将得分复制到eVar，并且区段可用于根据得分过滤数据。 查看[使用Edge Network机器人分数](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score)。 | 客户端逻辑停止为机器人执行Analytics服务器调用。 | VISTA规则会将流量从符合特定标准的机器人转移到单独的报表包。 |
| **机器人名称可用于报告？** | 是 | 否 | 否 | 否 | 否 | 是，如果您还将该机器人名称映射到eVar | 否 | 是 |
| **能够查看哪些页面正由机器人访问？** | 是 | 否 | 否 | 否 | 是 | 是 | 否 | 是 |
| **是否产生机器人的服务器调用成本？** | 是 | 是 | 是 | 是 | 是 | 是 | 否 | 是 |
| **机器人数据是否在数据馈送中可用？** | 否 | 否 | 是 | 否 | 是 | 是 | 否 | 是 |
| **是否能报告机器人流量，就好像它们是实际的服务器调用一样？** | 否 | 否 | 是 | 是 | 是 | 是 | 否 | 否 |
| **是否能从数据集中追溯性地删除数据？** | 否 | 否 | 是，在实现声明的ID之后 | 是 | 是，在实现分数之后 | 是，将分数映射到eVar后 | 否 | 否 |
| **是否受标准中的唯一限制的约束？** | 否 | 否 | 否 | 是 | 否 | 否 | 否 | 否 |
| **是否有额外费用？** | 否 | 否 | 可能会，具体取决于Analytics SKU | 否 | 是 | 否 | 否 | 是 — 实施和维护VISTA规则的成本 |
