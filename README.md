# 藏书间

[![最新版本](https://img.shields.io/github/v/release/REDR-Works/CangShuJian?label=最新版本&color=216367)](https://github.com/REDR-Works/CangShuJian/releases/latest)
[![累计下载](https://img.shields.io/github/downloads/REDR-Works/CangShuJian/total?label=累计下载&color=3478ad)](https://github.com/REDR-Works/CangShuJian/releases)
![支持系统](https://img.shields.io/badge/支持系统-Windows%2010%20%2F%2011%20x64-596475)

藏书间（CangShuJian）是一款 Windows 本地实体收藏管理软件。你可以按画师整理漫画、同人志、画集、杂志和动漫周边。买书前，搜一下书名，再按语言版本和收藏状态筛选，就能查清哪一版已经到手、哪一版还在路上。

**English** · CangShuJian is a Windows desktop app for cataloging physical collections of manga, doujinshi, art books, magazines, and anime merchandise. Organize items by artist, browse covers, and import or export Excel spreadsheets. Your collection is stored locally.

**日本語** · 蔵書間（CangShuJian）は、漫画・同人誌・画集・雑誌・アニメグッズをパソコン上で管理できる Windows 向けの蔵書・コレクション管理ソフトです。作家別の整理、表紙の一覧表示、Excel での一括登録や書き出しに対応しています。

![日间卡片书架，按发行日期排列的 16 件收藏](images/01-shelf.png)

*在左侧切换画师，或从全部收藏中按封面找书。本文截图使用虚构的画师、作品、价格和自制演示封面。*

## 下载与安装

在项目的 [Releases（发布版本）](https://github.com/REDR-Works/CangShuJian/releases) 中打开 **v1.0.0**，从 **Assets（下载文件）** 下载 `CangShuJian-v1.0.0.zip`。完整解压后运行 `藏书间 v1.0.0.exe`，同目录附有使用说明。

支持 Windows 10 / 11 x64。安装程序未做数字签名，请从本项目的发布页下载并核对 ZIP 的 SHA-256 校验值。电脑缺少 Microsoft Edge WebView2 时，安装向导需要联网补齐。

安装时可以选择收藏数据的保存位置。首次打开是空收藏库，可以逐件登记，也可以导入已有表格。

## 用 Excel 批量登记

打开「更多 → Excel 导出与导入 → 导入 Excel」，点击「下载标准模板」。在「收藏登记」页每行填一件收藏，另一个「填写示例」页可供参考，默认跳过。

**只填作品名称就能导入。** 模板默认显示画师、封面、作品名称、购入价格和发行日期五列。画师留空时，作品会归入「杂项」。

![Excel 收藏登记模板默认五列及四条填写示例](images/template-basic.png)

*封面可以留空。要带图导入时，在「封面」列每格放一张图片，图片对齐对应行。导入时会按原比例缩放到高 900 像素并压缩。*

点击 Excel 列标上方的 **＋**，即可展开另外九列，补充语言版本、分类、官方定价、定价币种、收藏状态、购买日期、收货日期、标签和备注。

![展开的九个选填字段，从语言版本到备注](images/template-extra.png)

### 从表格到书架

已有 XLSX、XLSM 或 CSV 表格也可以直接选择文件。预览时可调整列对应关系和默认值。疑似重复项默认跳过，也可以只补空白字段或另行新增。确认导入前会自动生成完整备份。

![导入预览显示新增十件、可提取八张封面](images/03-import.png)

*这份演示表共有 10 件收藏，8 件带浮动图片，2 件没有封面。预览显示可提取 8 张封面。*

![十条记录导入后的书架，雨巷和白昼月亮显示暂无封面](images/import-result.png)

*10 件全部导入。《白昼月亮》只填了作品名称，自动归入「杂项」，以后可以再补上价格和封面。*

## 登记一本书

点击「添加收藏」，填写作品名称和画师。电脑版可以直接粘贴或拖入封面。官方定价可切换币种，实际购入价格以人民币记录。发行、购买和收货日期分开填写，购买和收货日期还可以点「今天」。

![编辑收藏，记录日元定价、人民币购入价格、三个日期和多行备注](images/02-edit.png)

*《潮汐来信》的定价是 3,200 日元，实际购入价是 168 元。可以同时选中「亲签」和「套装」，再用多行备注记下附赠品和存放位置。*

## 查看收藏统计

![收藏概览中的分类、语言版本、画师、价格分布和标签](images/04-overview.png)

*「收藏概览」显示 16 件收藏的构成，其中 11 件已收、3 件在途、2 件待收。*

![按画师比较已收金额的条形图和明细表](images/05-detail.png)

*在「详细统计」中按画师比较已收金额，点击图表可查看对应作品。金额和均价只计算已收且购入价格明确的作品。*

「收藏报告」可以按发行、购买或收货日期生成月度、年度和全周期报告。

## 切换视图与备份

在「显示设置」中可以切换卡片视图和列表视图。两种视图都支持日间和夜间模式，切换视图会保留当前配色。想更换配色，可以打开「更多 → 外观与主题 → 显示模式」。

![日间模式下的列表视图](images/06-list.png)

*同一批收藏切换到列表视图后，可以逐行核对版本、购入价格、状态和备注。*

收藏资料保存在电脑上。需要整理明细时可以导出 Excel。换电脑或重装前，可从「更多 → 备份与恢复」导出包含图片的完整 ZIP 备份。恢复会替换目标收藏库，请先备份目标库中的资料。

手机局域网访问仍在测试中。使用时请保持电脑版运行，并让手机和电脑连接同一局域网。

## 反馈问题

打开 [Issues（问题反馈）](https://github.com/REDR-Works/CangShuJian/issues)，点击 **New issue（新建问题）**，选择 **BUG 反馈**。请写明版本、操作步骤和实际表现。提交前请遮住截图中的个人资料、文件路径和访问密钥。
