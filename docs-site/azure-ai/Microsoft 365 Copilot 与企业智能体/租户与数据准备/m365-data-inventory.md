---
title: 数据盘点与内容责任人清单
slug: m365-data-inventory
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/purview/sensitivity-labels
  - https://learn.microsoft.com/en-us/purview/sensitivity-labels-teams-groups-sites
  - https://learn.microsoft.com/en-us/sharepoint/site-permissions
  - https://learn.microsoft.com/en-us/sharepoint/manage-site-collection-administrators
---

# 数据盘点与内容责任人清单

数据盘点表按站点或库逐行记录六个字段：数据源、站点或库、内容责任人、敏感级别、是否进入试点和所有者。这张表是上线前的交付件，风险判定和试点范围以它为输入，权限验证也依赖它。租户管理员、SharePoint 管理员、数据治理人员和站点所有者在上线前逐站点填写这张表。

## 解决的典型问题

- 盘点表每一列填什么、怎么取值：见“盘点表字段”。
- 站点所有者在上线前要承担哪些责任：见“站点所有者的上线责任”。
- 盘点表交给下游后如何使用和更新：见“盘点表的使用与更新”。

## 盘点表字段

表中的六个字段记录责任与分级结果。敏感级别一列填写标签名称：容器标签设在 SharePoint 站点、Teams 站点等容器上，文件标签直接标在文件上。

| 字段 | 填写内容 | 填写要点 |
|---|---|---|
| 数据源 | 内容所在的位置，如 SharePoint 站点、OneDrive 或 Teams 文件 | 每个数据源单独列出 |
| 站点或库 | 站点名称与文档库名称 | 标注是否为组连接站点（关联了 Microsoft 365 组或 Teams 团队的站点） |
| 内容责任人 | 负责该库内容准确性与更新的业务人员 | 与所有者分开记录 |
| 敏感级别 | 站点容器标签与文件标签的名称 | 两者分别记录，互不替代 |
| 是否进入试点 | 是或否 | 按试点数据范围的规则判定，并注明依据 |
| 所有者 | 站点所有者，对站点拥有完全控制权 | 组连接站点的所有者来自组或团队所有者 |

内容责任人与所有者分开记录。所有者管理站点与权限，内容责任人对库内容的准确性与更新负责，两者可以是同一人。

敏感度标签是 Microsoft Purview 用来分类并施加保护的标签，由在 Purview 中配置标签的管理员创建。官方举例的类别为 Personal、Public、General、Confidential 和 Highly Confidential，类别可自定义。标签以元数据形式随文件保存，一个项目只能应用一个敏感度标签。

站点容器标签设置的是站点的保护配置，如隐私、外部用户访问和外部共享，不会自动给站点内的文件打标签。文件仍需按自身的标签设置，因此盘点时两类标签要分别记录。

## 站点所有者的上线责任

站点所有者对 SharePoint 站点拥有完全控制权。站点管理员（Site admins，旧称站点集管理员）拥有相同的完全控制，并能访问站点内所有项目，包括已中断权限继承的项目。关联了 Microsoft 365 组或 Teams 团队的站点中，组或团队所有者会自动成为站点所有者。

| 责任 | 具体做法 | 依据 |
|---|---|---|
| 确认所有者名单 | 检查站点所有者，人员离岗或转岗后及时替换 | SharePoint 管理中心的 Membership 面板可修改；组连接站点通过增删组所有者调整 |
| 通过组授权 | 优先把访问权限授予组或团队成员 | 官方建议通过组或团队成员身份管理站点权限 |
| 检查站点标签 | 确认站点容器标签与站点内容相符 | 组连接站点修改标签需组所有者，非组连接站点需 SharePoint 站点管理员 |

直接加入站点所有者组的人员，不会因此获得组或团队的访问权限，需要单独加入组或团队。成员拥有编辑权限，访客只有查看权限，盘点时两类名单分别记录。

## 盘点表的使用与更新

盘点表从建立到定期检查，各节点的动作与负责角色如下：

| 节点 | 动作 | 负责角色 |
|---|---|---|
| 盘点开始 | 按数据源列出站点与库，逐行建档 | SharePoint 管理员 |
| 填写完成 | 确认所有者与内容责任人，并核对成员和访客范围 | 站点所有者 |
| 风险判定 | 将表交给过度共享风险评估，结论另记，不写入本表 | 数据治理人员 |
| 试点选择 | 按试点范围回填“是否进入试点” | 试点负责人 |
| 站点或标签变更 | 更新对应行，保留旧值与变更日期 | 站点所有者 |
| 定期检查 | 检查所有者名单与标签，过期的行标记后更新 | SharePoint 管理员 |

交付前，表格应附上填写人与填写日期，并由站点所有者确认后再进入风险判定。

## 相关页面

- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：说明 Copilot 访问数据时受哪些权限约束，盘点成员关系的原因在此。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：风险判定的归属页，本表是其输入。
- [试点数据范围选择：站点、库与部门](https://docs.lunalight.top/article/m365-pilot-data-scope)：决定哪些站点或库进入试点。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：盘点后标签策略的上线前配置。

## 限制

- 本表只记录责任与分级结果，不判定风险；风险判定见相关页面中的过度共享风险评估。
- 官方说明敏感度标签的类别可以自定义。各组织按自身情况确定映射方式与检查周期。
- 这里不讨论站点生命周期与无所有者（ownerless）站点的处理，具体能力与状态以 [SharePoint 站点权限参考](https://learn.microsoft.com/en-us/sharepoint/site-permissions) 为准。

## 参考来源

- [Learn about sensitivity labels | Microsoft Learn](https://learn.microsoft.com/en-us/purview/sensitivity-labels)：讲标签类别、元数据保存、一个项目只能应用一个标签，以及标签策略的发布
- [Use sensitivity labels to protect collaborative workspaces (groups and sites)](https://learn.microsoft.com/en-us/purview/sensitivity-labels-teams-groups-sites)：讲容器标签的保护范围、不自动给文件打标签，以及修改标签的角色与上传提醒
- [Admin center site permissions reference - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/site-permissions)：讲站点所有者与站点管理员的权限、组连接站点所有者的来源，以及成员与访客的权限
- [Manage site admins - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/manage-site-collection-administrators)：讲站点管理员的添加与移除、Membership 面板，以及主要管理员与最少权限的建议
