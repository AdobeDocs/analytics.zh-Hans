---
title: 在 Adobe Analytics 中删除机器人
description: 如何删除 Adobe Analytics 中的机器人
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# 在 Adobe Analytics 中删除机器人

Adobe Analytics提供了多个用于从报表中删除机器人流量的选项：

## 使用机器人规则

**[!UICONTROL Analytics]** > **[!UICONTROL 管理员]** > **[!UICONTROL 报表包]** > **[!UICONTROL 编辑设置]** > **[!UICONTROL 常规]** > **[!UICONTROL 机器人规则]**&#x200B;中同时支持标准和自定义的机器人过滤方法：

| 规则类型 | 描述 |
|--- |--- |
| 标准 IAB 机器人规则 | 选择&#x200B;**[!UICONTROL 启用 IAB 机器人过滤规则]**&#x200B;可使用 [IAB &#x200B;](https://www.iab.com/)的（国际广告局的）国际蜘蛛程序和机器人列表来删除机器人流量。 大多数客户至少都会选择此选项。 |
| 自定义机器人规则 | 您可以根据用户代理、IP 地址或 IP 范围定义和添加自定义的机器人规则。 |

有关详细信息，请参阅[了解和配置机器人规则](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md)。

## 使用Edge Network机器人分数 {#edge-bot-score}

如果您通过Adobe Experience Platform Edge Network将数据发送到Adobe Analytics，则还可以使用[数据流机器人检测](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/datastreams/bot-detection)。 数据流机器人检测将`0`到`1`之间的机器人得分添加到每个事件，其中`0`表示该事件不被视为机器人流量。 根据您的数据流配置，得分可以包含小数值，这些小数值反映了Edge Network对事件来自机器人的置信度。

通过Edge Network发送的Analytics数据同时通过这两个系统：数据流机器人检测添加机器人分数，然后Analytics应用报表包的[机器人规则](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md)。 Analytics机器人规则不使用机器人得分，因此得分不会自行从报表中删除任何数据。 由于Analytics机器人规则已删除与其匹配的点击，因此机器人得分对于这些规则未捕获的流量最有用，例如由基于信号的检测或数据流机器人检测规则标记的事件。 要在报表中使用机器人分数，请执行以下操作：

1. 创建将上下文数据变量`a.x.botdetection.score`复制到eVar的[处理规则](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md)。 得分作为此上下文数据变量到达，因为`botDetection.score`不是Analytics自动映射的[XDM字段之一](/help/implement/aep-edge/xdm-var-mapping.md)。
1. 在eVar的[设置](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md)中，将&#x200B;**[!UICONTROL 过期时间]**&#x200B;设置为&#x200B;**[!UICONTROL 点击]**，以便每个得分仅应用于它来自的事件。
1. [生成一个区段](/help/components/segmentation/segmentation-workflow/seg-build.md)，该区段不包括您视为机器人流量的机器人得分值。 将该区段应用于您的Analysis Workspace项目，或在[虚拟报表包](/help/components/vrs/vrs-about.md)中使用它以从所有报表中删除该流量。

>[!TIP]
>
>eVar值为文本，因此区段无法以数字形式比较机器人分数。 请改用文本运算符，如&#x200B;**[!UICONTROL 等于]** `1`或&#x200B;**[!UICONTROL 开头为]** `0.9`。

要报告匹配的机器人或规则的名称，请将`a.x.botdetection.name`映射到第二个eVar。

## 使用 Adobe 工具组合

此外，由于机器人发展较快，因此 Adobe 提供了其他几个强大的功能，如果定期将这些功能合理组合在一起，将有助于提高其数据质量。 这些功能包括：访客ID服务、分段、Data Warehouse、客户属性和虚拟报表包。 以下概述了如何使用这些工具。

### 步骤1：将访客的ECID传递到新声明的ID {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

要开始，请在 [People Core Service](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=zh-hans) 中创建新声明的 ID。 将访客的ECID传递到此新声明的ID中，这可以使用Adobe Experience Platform[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=zh-Hans)中的标记快速轻松地完成。 我们使用名称“ECID”作为声明的 ID。

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

以下介绍了如何通过数据元素捕获此ID。 请确保正确地将IMS组织ID填充到数据元素中。

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

设置此数据元素后，请按照[这些说明](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=zh-Hans)将声明的ID传递到使用Adobe Experience Platform中的标记的ECID工具中。

### 步骤 2：使用分段识别机器人

现在，您已将访客的 ECID 传递到已声明的 ID 中，下面可以使用 [Analysis Workspace 中的分段](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md)来识别行为类似于机器人的访客。 机器人通常通过其行为进行定义：单次访问、异常用户代理、未知的设备/浏览器信息、无反向链接、新访客、异常登陆页面等。借助Workspace深入分析和分段功能的力量，可以识别逃过IAB过滤和报表包机器人规则的机器人。 例如，以下是您可以使用的区段的屏幕截图：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### 步骤 3：通过 Data Warehouse 导出区段中的所有 [!DNL ECIDs] {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

现在，您已使用区段识别了机器人，下一步是使用Data Warehouse提取与此区段关联的所有ECID。 此屏幕截图显示了应如何设置 [Data Warehouse](/help/export/data-warehouse/data-warehouse.md) 请求：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

请记住将[!UICONTROL Experience Cloud访客ID]用作您的维度并应用“机器人”区段。

### 步骤4：将此列表作为客户属性传递回Adobe

Data Warehouse 报表到达之后，您就有了必须从历史数据中筛选出去的 ECID 列表。 将这些 ECID 复制并粘贴到一个空白的 .CSV 文件中，该文件只包含两列：ECID 和机器人标志。

* **ECID**：确保此列标题与您为以上新声明的 ID 提供的名称相匹配。
* **机器人标记**：添加“机器人标记”作为客户属性架构维度。

将此.CSV文件用作“客户”属性导入文件，然后按照此[博客帖子](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers)中的说明，将报表包订阅给“客户”属性。

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### 步骤5：创建一个利用新“客户”属性的区段

在您的数据集得到了处理并集成到 Analysis Workspace 之后，创建另一个利用您的新“机器人标记”客户属性维度的区段，以及一个[!UICONTROL 排除]容器：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### 步骤6：将此区段用作虚拟报表包过滤器

最后，创建使用此区段的[虚拟报表包](/help/components/vrs/vrs-about.md)以过滤掉已识别的机器人：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

这些新区段虚拟报表包现在会生成更干净的数据集，其中删除了已识别的机器人。

### 步骤 7：定期重复步骤 2、3 和 4

设置至少一个月的提醒以识别和过滤新的机器人，最好在定期计划的分析之前进行。

>[!MORELIKETHIS]
>
>* [更好的机器人阻止（第1部分）：基本知识](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=zh-Hans)
>* [更好的机器人阻止（第2部分）：识别机器人并利用CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=zh-Hans)
>* [更好的机器人阻止（第3部分）：点击调控器](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=zh-Hans)

