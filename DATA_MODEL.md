# ForeverArchive 档案数据模型（Data Model）

状态：第一阶段草稿 · 待人工审核
版本：v0.1.0-draft

---

## 1. 模型总览

ForeverArchive 的数据模型由三层构成：

```
┌─────────────────────────────────────────────────────┐
│  概念层：档案对象 Item                                │
│  （人理解的逻辑单位：一个作品 + 描述 + 来源 + 历史）      │
├─────────────────────────────────────────────────────┤
│  语义层：元数据词汇表                                  │
│  描述性 = Dublin Core (DCMI Terms)                    │
│  保存/来源 = PREMIS（对象、事件、权限）                  │
│  打包 = BagIt；布局 = OCFL                             │
├─────────────────────────────────────────────────────┤
│  物理层：存储布局                                      │
│  OCFL 对象目录 + BagIt 数据包 + SHA-256 fixity 清单     │
└─────────────────────────────────────────────────────┘
```

设计立场：**概念层是本项目自定义的，语义层与物理层尽量采用国际开放标准**，使数据在任何时刻可以脱离本项目软件被读取。

## 2. 核心实体

### 2.1 档案对象（Item）

| 属性 | 说明 | 映射 |
|------|------|------|
| item_id | 全局唯一标识符（分配方案 PENDING HUMAN DECISION） | PREMIS ObjectIdentifier / DC identifier |
| title | 标题 | DC title |
| description | 描述 | DC description |
| creator | 创建者（提交者声明） | DC creator |
| created | 内容创建时间（声明） | DC created |
| ingested_at | 摄取时间（系统记录） | PREMIS EventDateTime |
| language | 语言 | DC language |
| license | 许可证声明（提交者声明） | DC rights |
| access_state | 访问状态 | 本项目扩展词表 |
| versions | 版本列表（只增不改） | PREMIS Event 序列 |
| representations | 表示列表 | PREMIS Object / METS fileSec |

**关键约束：**

- `creator`、`license`、`created` 等字段全部是**提交者声明**，系统记录"声明"而非"事实"（完整性/来源/真实性三分原则的落地）。
- Item 一经创建，`item_id` 与初始摄取事件不可变。

### 2.2 文件（File）

| 属性 | 说明 | 映射 |
|------|------|------|
| file_id | 文件唯一标识 | PREMIS ObjectIdentifier |
| path | 包内相对路径 | BagIt payload 路径 / OCFL content 目录 |
| sha256 | SHA-256 校验和 | PREMIS messageDigest (SHA-256) |
| size | 字节数 | PREMIS objectCharacteristics size |
| format | 格式（MIME + 文件签名识别结果） | PREMIS formatName / DC format |
| originality | 原始文件 / 派生文件 | 本项目扩展（PREMIS relatedObject 可表达派生关系） |

### 2.3 表示（Representation）

一个 Item 可有多个表示：`original`（必选，字节级原始文件）、`derivative`（可选：转码副本、OCR 文本等）。派生表示 MUST 记录其生成方式与来源文件，派生永不替换原始。

### 2.4 版本（Version）

```
Version n = {
  version_id, created_at, event_type,
  change_summary,
  manifest: { 文件路径 → sha256 }   # 该版本完整清单
}
```

版本清单是内容寻址的：给定 manifest 与数据，任何人可独立验证该版本的完整性。这与 OCFL 的 version 机制直接对应（见 § 4.3）。

### 2.5 事件（Event）

| 事件类型 | 触发 | 记录内容 |
|----------|------|----------|
| ingestion | 摄取 | 时间、来源声明、初始清单 |
| fixity_check | 周期/手动校验 | 副本、结果、失败详情 |
| replication | 复制到新 Provider | 源/目标、目标 fixity |
| version_create | 内容变更 | 新版本清单 |
| access_change | 访问状态变更 | 前后状态、依据 |
| deletion | 删除 | 删除语义类型、依据（粒度 PENDING） |
| migration | 格式迁移/存储迁移 | 迁移前后对照 |

事件字段映射 PREMIS Event（eventIdentifier / eventType / eventDateTime / eventDetail / eventOutcomeInformation / linkingAgentIdentifier）。第一阶段事件按 append-only 日志建模，防篡改签名机制 **PENDING HUMAN DECISION**。

## 3. 国际开放标准研究（适用范围 · 相互关系 · 采用方式）

五项标准不是并列的可选项，而是**各管一段、互相咬合**的流水线：

```
提交 → [BagIt] 传输/打包 → [PREMIS] 语义描述 → [METS] 结构封装
     → [OCFL] 长期存储布局 → [Dublin Core] 对外发现与检索
```

### 3.1 Dublin Core（DC / DCMI Metadata Terms）

- **适用范围**：描述性元数据的最小公共词汇——标题、创建者、主题、日期、语言、权利等 15 项核心元素及其扩展词表（Terms）。
- **在本项目中的角色**：**对外发现层**。它是检索、跨库互操作、和公众理解档案的通用语言。任何人用任何工具都能读 DC。
- **局限**：DC 不处理保存流程。它不回答"这个文件是否被校验过、经过几次迁移"——这正是 PREMIS 的领域。
- **采用方式**：作为必选核心词汇（MUST），以 JSON-LD 序列化（`dct:` 前缀），允许受控扩展本项目词表（`fa:` 前缀）。**注意**：DC 中的 creator/rights 字段在本项目一律标注为提交者声明。

### 3.2 PREMIS（ Preservation Metadata: Implementation Strategies ）

- **适用范围**：**保存流程元数据**的事实标准（ISO/DSI，Library of Congress 维护，v3 为当前主流）。核心数据字典只含四类实体：**Object（对象）、Event（事件）、Agent（操作主体）、Rights（权利）**。
- **在本项目中的角色**：**来源链与完整性记录的骨架**。每一次 fixity 校验、每一次迁移、每一次删除都是一条 PREMIS Event；文件格式、校验和、大小是 PREMIS Object 的 technicalCharacteristics。
- **与 DC 的关系**：DC 回答"这是什么"，PREMIS 回答"它经历了什么、凭什么可信"。两者互补而非竞争——学术与实践中通常 DC 做发现、PREMIS 做保存（如许多国家级数字图书馆的做法）。
- **采用方式**：语义与字段名按 PREMIS v3 数据字典建模；第一阶段序列化采用 JSON（PREMIS 有 JSON 互操作实践），XML 序列化 SHOULD 支持。Agent 实体第一阶段简化处理（个人提交者 + 系统组件），匿名/实体类型扩展 **PENDING HUMAN DECISION**。

### 3.3 METS（Metadata Encoding and Transmission Standard）

- **适用范围**：用一个 XML 文档**封装**一个数字对象的全部结构：文件清单（fileSec）、结构地图（structMap）、以及挂接各种元数据的框架。
- **在本项目中的角色**：**封装/交换格式**，用于"把一个档案对象整体搬走"的场景——例如导出给其他机构、或提交给国家级图书馆系统。
- **与 PREMIS/DC 的关系**：METS 本身几乎不定义语义词汇，它是**容器**：PREMIS 与 DC 段落挂在 METS 的 mdSecType 框架下。典型实践即"METS 包裹 PREMIS + DC"。
- **采用方式**：作为**导出与互操作格式**（SHOULD 支持），不作为日常存储格式（日常存储用 OCFL + JSON，见 § 4.3 的理由）。METSRights 与本项目权利模型的对齐方式 **PENDING HUMAN DECISION**。

### 3.4 BagIt（RFC 8493，IETF 标准化）

- **适用范围**：一个极简的"文件袋"规范：目录 + `bagit.txt` + `manifest-<algo>.txt`（文件路径 → 校验和）+ 可选 tag manifest。它只解决**打包与校验**，不管内容语义。
- **在本项目中的角色**：**传输与落盘的最小单元**。任何两个节点之间搬运档案、以及写入存储 Provider 的物理形态，都以 BagIt 包为基准。它的巨大优点是：规范一页纸可读完，十年后任何具备基本编程能力的人都能读取。
- **与 OCFL 的关系**：BagIt 管"一袋怎么装、怎么验"，OCFL 管"一袋放进仓库后如何随时间演进"。OCFL 仓库内的 payload 本身可以用 BagIt 约定组织。实践中两者高度互补。
- **采用方式**：MUST 采用（RFC 8493），校验算法起步为 SHA-256。

### 3.5 OCFL（ Oxford Common File Layout ）

- **适用范围**：**存储层布局标准**（v1.0，2019 年由多机构社区发布）：定义对象目录结构、版本目录（v1, v2, ...）、清单文件（manifest.json）、校验清单（inventory.json + inventory.json.sha512）。本质思想：**整个仓库就是一堆普通文件和目录，版本以内容寻址方式叠加**。
- **在本项目中的角色**：**物理层的长期骨架**，直接实现 FR-7（可迁移性）与版本只增不改（FR-3）。OCFL 的设计目标与本项目高度重合：社区明确以"不依赖特定软件、米字级长期可用"为目标。
- **与 BagIt 的关系**：OCFL inventory 解决版本化，BagIt 解决搬运打包；OCFL 社区实践中有"OCFL 对象内 payload 兼容 BagIt 布局"的映射约定。
- **采用方式**：MUST 采用 OCFL 1.0 作为存储布局；版本号与本项目 Version 实体一一对应；inventory 使用 OCFL 规范默认的 SHA-512 清单校验（注意：对象内文件 fixity 仍以 SHA-256 为主记录，与 OCFL 清单算法并存——两者各司其职）。
- **备选方案对比**：BagIt-only（无版本化语义，需自建版本层）、自研布局（迁移成本与信任成本高）、数据库中心化布局（违反 NFR-1.2 与章程原则 2）。OCFL 是唯一同时满足"开放标准 + 版本化 + 纯文件系统可读"的选项。

### 3.6 标准关系总结

| 问题 | 答案来自 | 采用级别 |
|------|----------|----------|
| 这份档案"是什么"？ | Dublin Core | MUST |
| 它经历了什么、凭什么可信？ | PREMIS | MUST |
| 怎么把它整体搬走/交换？ | METS（+ 内嵌 DC/PREMIS） | SHOULD |
| 怎么打包传输和落盘？ | BagIt (RFC 8493) | MUST |
| 存储目录怎么组织、版本怎么叠加？ | OCFL 1.0 | MUST |

## 4. 物理布局（示意）

### 4.1 存储根（OCFL 仓库）

```
storage-root/
└── fa-root/
    └── <item_id 分区>/          # 分区方案 PENDING
        └── <item_id>/           # 一个 OCFL 对象 = 一个档案对象
            ├── 0=ocfl_1.0
            ├── inventory.json + inventory.json.sha512
            ├── v1/              # 初始摄取版本
            │   ├── inventory.json
            │   └── content/
            │       └── <原始文件...>
            ├── v2/              # 后续版本（内容寻址叠加）
            └── ...
```

### 4.2 传输包（BagIt）

```
bag-<item_id>-<version_id>/
├── bagit.txt
├── bag-info.txt              # 外部描述（源组织等）
├── manifest-sha256.txt       # payload 清单
├── tagmanifest-sha256.txt
├── data/
│   ├── original/...
│   └── metadata/
│       ├── dublincore.json   # DC 描述（JSON-LD）
│       ├── premis.json       # 事件与对象保存元数据
│       └── versions/…
└── METS.xml                  # 可选封装导出（SHOULD）
```

### 4.3 元数据序列化

- 描述元数据：JSON-LD（DC Terms 上下文）
- 保存元数据：JSON（PREMIS v3 字段）
- 结构封装（导出场景）：METS XML
- 全部格式公开可读，满足 NFR-1.2。

## 5. 待决事项汇总（本文件范围内）

- `item_id` 分配方案与分区规则 — **PENDING HUMAN DECISION**
- 事件链防篡改机制（是否引入 Merkle 树 / 外部时间戳服务）— **PENDING HUMAN DECISION**
- METSRights 与本项目权利模型对齐 — **PENDING HUMAN DECISION**
- PREMIS Agent 实体细化（匿名提交者支持）— **PENDING HUMAN DECISION**
