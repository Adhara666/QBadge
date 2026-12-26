<p align="center">
  <img src="docs/images/banner.png" alt="QBadge" width="100%">
</p>

<p align="center">
  简体中文 | <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Zotero-8%20%7C%209%20%7C%2010%20%7C%2011-CC2936" alt="Zotero 8-11">
  <img src="https://img.shields.io/badge/version-0.5.1-blue" alt="version 0.5.1">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey" alt="platform">
</p>

# QBadge

在 Zotero 条目列表中显示中科院期刊分区、高校期刊分区、JCR 2025 四分区与 JIF 2025 影响因子。

![QBadge 条目列表](docs/images/overview.png)

## 功能

- **四列独立显示**：`QBadge（中科院2025）`、`QBadge（高校分区）`、`QBadge（JCR2025）`、`QBadge（JIF2025）`
- **中科院分区**：大类 / 小类 / TOP，1–4 区配色；小类可选、可排序
- **高校分区**（暂只支持地大，以地大为例）：按学科显示 T1–T6，T1–T4 沿用中科院配色，T5/T6 独立配色
- **JCR 2025 分区**：按学科显示 Q1–Q4，标签带学科短名；配色与中科院 1–4 区完全一致
- **JCR 优先学科**：默认显示最佳学科分区，也可指定优先学科；该刊不属于优先学科时自动回退最佳分区
- **JIF 2025 影响因子**：数字居中、继承 Zotero 亮/暗主题文字色；支持数值排序，`<0.1` 与未提供值单独处理
- **悬浮提示**：标签显示完整学科名、分区、排名和匹配方式；JCR 会列出全部学科分区
- **缩写与别名**：内置 9,201 条期刊缩写索引；ISSN 缺失时可识别 `Atmos. Meas. Tech.` 这类缩写，也可在设置页手动维护“缩写 → 完整刊名”
- **列顺序可自定义**：QBadge 四列可在设置页用 ↑/↓ 调整，也可直接在条目列表表头拖拽
- **离线可用**：安装包内置数据，不联网、不上传、不需要 API Key
- **跨平台**：Windows / macOS / Linux

> 高校分区目前仅支持 **中国地质大学（武汉）**。其他高校暂未支持；如果你希望加入自己学校的目录，欢迎在 Issues 中提出，附上学校名称和目录文件。

## 安装

1. 下载最新 `.xpi`：[Releases](../../releases/latest)
2. Zotero → 工具 → 插件 → 齿轮 → Install Plugin From File…
3. 选择 `.xpi`，重启 Zotero
4. 在条目列表**表头右键**，按需勾选 `QBadge（中科院2025）`、`QBadge（高校分区）`、`QBadge（JCR2025）` 和 `QBadge（JIF2025）`

> 新列默认隐藏，必须在表头右键里手动勾选一次。

## 使用

编辑 → 设置 → QBadge：

### 中科院分区

- 显示内容：大类 + 小类 / 仅大类 / 仅小类
- TOP 标签开关与位置
- 大类 / 小类顺序
- 小类按大类筛选
- 小类多选与编号排序（↑ / ↓ / ×）

### JCR 2025 分区

- 标签格式：学科短名 + 分区，例如 `遥感Q1`、`地科Q2`
- 优先学科：默认“自动（最佳学科分区）”，也可从 254 个 JCR 学科中选择一个
- 若指定优先学科，该刊属于该学科时显示对应分区；否则自动回退最佳学科分区
- JCR 没有中科院的大类/小类层级；一本刊可属于多个学科，各学科分区可能不同
- 悬浮提示会列出全部学科分区和排名

### JIF 2025 影响因子

- 独立数字列，居中显示，自动适配亮色/暗色主题
- 匹配顺序：印刷版 ISSN → eISSN → 完整刊名 → 期刊缩写
- `<0.1` 按低于 0.1 显示并参与排序；未提供 JIF 时显示 `—`

### 高校分区

- 高校：暂只支持中国地质大学（武汉）
- 学科多选（默认测绘科学与技术、地理科学）
- 编号排序（↑ / ↓ / ×）

### 期刊别名

- 用于 ISSN 缺失、刊名为缩写的条目
- 例如 `Atmos. Meas. Tech.` → `Atmospheric Measurement Techniques`
- 匹配顺序：ISSN → 手动别名 → 完整刊名 → 内置缩写

### 列顺序与悬浮提示

- QBadge 四列可在设置页底部用 ↑/↓ 调整相对顺序，也可直接拖拽表头
- 鼠标停在标签上时，会显示完整学科名、分区、排名；JCR 标签会列出该刊所有学科分区

<p align="center">
  <img src="docs/images/cas-tooltip.png" alt="中科院分区悬浮提示" height="190">
  <img src="docs/images/cug-tooltip.png" alt="高校分区悬浮提示" height="190">
  <img src="docs/images/jcr-tooltip.png" alt="JCR 分区悬浮提示" height="190">
</p>

## 配色

<table>
  <thead>
    <tr>
      <th align="center" valign="middle">分区</th>
      <th align="center" valign="middle">颜色</th>
      <th align="center" valign="middle">色块</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle">TOP</td>
      <td align="center" valign="middle">#8E44AD</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-top-v4.png" alt="TOP" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">1区 / 地大 T1 / JCR Q1</td>
      <td align="center" valign="middle">#C0392B</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q1-v4.png" alt="1区" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">2区 / 地大 T2 / JCR Q2</td>
      <td align="center" valign="middle">#E67E22</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q2-v4.png" alt="2区" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">3区 / 地大 T3 / JCR Q3</td>
      <td align="center" valign="middle">#F1C40F</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q3-v4.png" alt="3区" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">4区 / 地大 T4 / JCR Q4</td>
      <td align="center" valign="middle">#7F8C8D</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-q4-v4.png" alt="4区" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">地大 T5</td>
      <td align="center" valign="middle">#2E86C1</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-t5-v4.png" alt="T5" width="80" height="26" align="absmiddle"></td>
    </tr>
    <tr>
      <td align="center" valign="middle">地大 T6</td>
      <td align="center" valign="middle">#85C1E9</td>
      <td align="center" valign="middle"><img src="docs/images/swatch-t6-v4.png" alt="T6" width="80" height="26" align="absmiddle"></td>
    </tr>
  </tbody>
</table>

- 中科院 1–4 区、地大 T1–T4 与 JCR Q1–Q4 同色；TOP 独立紫色。
- 地大 T5、T6 使用蓝色系。

## 数据说明

<table>
  <thead>
    <tr>
      <th align="center" valign="middle">数据</th>
      <th align="center" valign="middle">版本</th>
      <th align="center" valign="middle">覆盖</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle">中科院期刊分区表</td>
      <td align="center" valign="middle">2025（官方终版）</td>
      <td align="center" valign="middle">21,772 本期刊</td>
    </tr>
    <tr>
      <td align="center" valign="middle">Clarivate Journal Citation Reports</td>
      <td align="center" valign="middle">2025</td>
      <td align="center" valign="middle">22,643 本期刊<br>254 个学科<br>32,215 条期刊—学科记录</td>
    </tr>
    <tr>
      <td align="center" valign="middle">中国地质大学（武汉）<br>期刊分类目录</td>
      <td align="center" valign="middle">2023</td>
      <td align="center" valign="middle">9,922 本期刊<br>38 个学科</td>
    </tr>
  </tbody>
</table>

- 中科院分区表自 2026 年起停止更新，2025 版为最终版。
- JCR 2025 包含 2025 JIF 与学科四分区；JCR 没有大类/小类层级，一本刊可属于多个学科。
- JCR 分区默认取最佳学科；设置优先学科后，若该刊属于优先学科则显示对应分区，否则回退最佳分区。
- 部分 AHCI/ESCI 期刊没有 JIF 四分区，但仍有 JIF；此时 JCR 分区列留空，JIF 列照常显示。
- JCR 数据来自 Clarivate Journal Citation Reports，仅供个人科研参考。
- 地大目录按学科划分，级别为 T1–T6；一本刊可属于多个学科，不同学科级别可能不同。
- 地大数据无 ISSN，匹配按「ISSN 映射 + 中英文刊名」。
- 内置 9,201 条期刊缩写索引，用于 ISSN 缺失时的缩写匹配。
- 未匹配到的期刊显示空白（悬浮可见「未收录」提示）；会议论文不显示。

## 支持更多高校

高校分区目前只内置中国地质大学（武汉）2023 目录，其他学校暂未支持。

如需加入你的学校，请在 Issues 中提供：

- 学校名称
- 目录名称与版本年份
- 目录文件（Excel / PDF 均可）
- 目录的学科划分和级别说明（如 T1–T5、A/B/C）

## 兼容性

- Zotero 8 / 9 / 10 / 11
- Windows / macOS / Linux
- **不支持 Zotero 7 及更早版本**

## 常见问题

- **装了插件但看不到列？**<br>
  在条目列表表头右键，勾选对应列。

- **某本刊没有标签？**<br>
  可能不在对应目录中；高校分区支持中文刊名匹配，中科院表只覆盖英文期刊。如果刊名是缩写且没有 ISSN，插件会先查内置缩写索引；仍不行可在设置页的“期刊别名”里手动添加。

- **TGRS 为什么中科院小类是 2 区？**<br>
  中科院大类和小类是两套算法；TGRS 大类为地球科学 1 区 Top，遥感小类为 2 区。

- **MDPI 的 Remote Sensing 为什么没有地大地理分区？**<br>
  地大 2023 目录中该刊只在测绘、信息与通信工程、地信、安全等学科，没有地理科学。

- **JCR 分区为什么带学科名？**<br>
  JCR 分区是按学科计算的，同一本刊在不同学科可能是不同分区。标签显示“学科短名 + Q 几”，悬浮提示列出完整学科名和排名。

- **为什么有些期刊有 JIF，却没有 JCR 分区？**<br>
  部分 AHCI/ESCI 期刊有 JIF，但 JCR 不为它们分配 JIF 学科四分区；JIF 列仍会正常显示。

- **标签上没有悬浮提示？**<br>
  请把鼠标停在标签上；提示会列出完整学科、分区和排名。若插件未收录，也会显示“未收录”。

- **提示插件未签名？**<br>
  这是本地安装的正常提示，选择继续安装即可。

## 隐私

插件完全离线运行，不收集、不发送任何数据。

## 反馈

请通过 [Issues](../../issues) 反馈问题，附上 Zotero 版本、操作系统和截图。

## 许可证

本插件为闭源软件，仓库仅提供安装包和文档，不包含源代码。

- 允许个人免费使用，以及分享未修改的原始安装包。
- 禁止反编译、修改、二次分发修改版或用于商业用途。
- 分区数据为个人搜集，分区数据版权归原机构所有，仅供个人科研参考；如权利人提出要求，将移除相关数据。

## 致谢

- 中科院文献情报中心《期刊分区表》
- Clarivate Journal Citation Reports（JCR）
- 中国地质大学（武汉）期刊分类目录
- Zotero 插件社区
