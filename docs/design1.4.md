# `fix-llm-xml` 1.4 解析架构设计文档

本文描述 `parse_xml` 的解析架构：内置安全解析器、统一字典后处理、双路径流程与相关 API。修复算法（token 扫描、单次建树、同名拆分、序列化规则）见《`fix-llm-xml` 容错解析设计文档》（design1.2.md），本文不重复。

## 1. 设计特性

1. **零第三方依赖**：语义解析基于标准库 `xml.parsers.expat`，字典转换由内置后处理器完成，运行时仅依赖标准库。
2. **安全解析**：禁用实体声明与外部实体；不解析 namespace，`ns:tag` 原文作为标签名。
3. **双路径解析**：合法 XML 走快速路径直接解析；解析失败时走修复路径，复用修复算法构建的语法树。两条路径共用同一棵 `Node` 树与同一个字典后处理器。
4. **text_tag 内容零损失**：快速路径中，`text_tags` 内含子元素的标签直接从原始输入提取内容子串，保证文本完整性。
5. **API 整理**：`parse_xml` 选项显式化；`fix_xml_with_text_tags` 提供建树与序列化两个公开子步骤；`get_xml_tag_text` 支持列表文本连接。

## 2. 数据结构

解析与修复共用同一套树结构，不引入新的元素类型：

- `Node`：元素节点，含 `name`、`attrs`、`children`、`segments` 等字段；
- `TextSegment`：文本段，含 `is_cdata` 等字段。

在此基础上定义两类标注与偏移字段：

- **解码标注**：`TextSegment.decoded`、`Node.attrs_decoded` 均为布尔字段，标注该文本段 / 属性值是否已完成实体解码。expat 快速路径中两者均为 `True`（expat 已完成解码）；修复路径保持输入原文，两者均为 `False`，由后处理器按标注解码。
- **内容偏移**：`Node.content_start` / `content_end` 为可选字节偏移，仅快速路径填写，用于 text_tag 原文子串提取：
  - `content_start`：开始标签之后第一个子事件的字节偏移；若开始标签后紧跟标准 `<![CDATA[` 标记，则回退到该标记的起始位置，使子串包含 CDATA 标记；无任何子事件时与 `content_end` 相同（空内容）。
  - `content_end`：本元素结束事件触发时的字节偏移（指向 `</`）；自闭合元素内容为空。

## 3. 内置安全解析器（快速路径）

基于标准库 `xml.parsers.expat`：

- `ParserCreate()` 不传 `namespace_separator`，标签名与属性名（含 `ns:` 前缀）原文直接作为键名。
- 安全配置：
  - `SetParamEntityParsing(XML_PARAM_ENTITY_PARSING_NEVER)`；
  - `EntityDeclHandler` 抛出异常，禁用实体声明；触发后由 `parse_xml` 转入修复路径；
  - `ExternalEntityRefHandler` 拒绝外部实体。
- 输入统一编码为 UTF-8 bytes 并一次性解析；所有偏移均为字节偏移，子串提取在 bytes 上切片后按 UTF-8 解码，避免 str/bytes 混算。
- 事件回调：`StartElementHandler` / `EndElementHandler` / `CharacterDataHandler` / `StartCdataSectionHandler` / `EndCdataSectionHandler`；`CommentHandler` 仅在 `process_comments=True` 时启用。
- 解析结果构建与修复路径同形态的树：字符数据与 CDATA 内容记为 `TextSegment`（以 `is_cdata` 区分），注释记为 `<!--` 开头的 raw 文本段；返回 document 根 `Node`，其 children 即顶层元素。

## 4. 统一字典后处理

`_node_tree_to_dict` 以 `Node` 树为输入（快速路径与修复路径共用），提供 xmltodict 兼容的字典语义，支持以下选项：

| 选项 | 默认值 | 语义 |
|---|---|---|
| `strip_whitespace` | `True` | 文本与注释去首尾空白 |
| `process_comments` | `False` | 注释写入 `comment_key` 对应键 |
| `force_list` | `None` | 命中的标签名对应键恒为列表 |
| `force_cdata` | `False` | `True` 时所有含文本元素输出 `{cdata_key: text}`；为标签名列表时仅对列表内标签生效 |
| `attr_prefix` | `'@'` | 属性键前缀 |
| `cdata_key` | `'#text'` | 文本键名 |
| `comment_key` | `'#comment'` | 注释键名 |

通用规则：重复键转列表；纯文本元素输出字符串（`force_cdata` 命中除外）；带属性或注释的元素输出 dict；CDATA 文本与普通文本同为字符数据合并。

实体解码依据解码标注在转换时按需进行，无独立的整树规范化步骤：

- `TextSegment` 且 `is_cdata=True`：CDATA 内容为字面文本，任何路径均不做实体解码。
- `TextSegment` 且 `is_cdata=False`：`decoded=True` 直接使用；`decoded=False` 做一次合法实体解码（五个预定义实体与数字字符引用；无法构成合法实体的裸 `&` 原样保留）。
- 属性值：`attrs_decoded=True` 直接使用；`attrs_decoded=False` 做一次同样的合法实体解码。
- raw 段在转换时内联处理：以 `<!--` 开头按注释处理（文本原样并按 `strip_whitespace` 处理，是否输出由 `process_comments` 控制）；否则经 `_parse_xml_tag` 解析为自闭合叶子元素参与转换，其属性值按未解码处理。

两条路径的解码次数一致：快速路径由 expat 解码一次，修复路径由后处理器按标注解码一次；实体不会被二次解码。

## 5. `parse_xml` 流程

```
xml_str = find_xml_document(s, root, with_tag=True)
if not xml_str:
    return None
try:
    tree = _parse_with_expat(xml_str, process_comments=...)   # 快速路径，decoded=True
except expat.ExpatError:
    tree = build_xml_tree(xml_str, text_tags)                 # 修复路径，decoded=False
return _node_tree_to_dict(tree, text_tags=text_tags, source=..., 各选项)
```

- 快速路径解析成功即止；`text_tags` 标签含子元素时走原文子串提取（见第 6 节），不进入修复路径。
- 顶层元素数不等于 1 时返回 `None`。
- 函数签名（选项显式列出，不透传第三方解析器参数）：

```
parse_xml(s, root, text_tags=None, strip_whitespace=True, process_comments=False,
          force_list=None, force_cdata=False, attr_prefix='@', cdata_key='#text', comment_key='#comment')
```

## 6. text_tag 原文子串提取（快速路径）

元素名在 `text_tags` 且存在子节点时，取 `source[content_start:content_end]` 作为该元素的文本，替代按树转换：

- 对子串做一次 CDATA 感知的实体解码：`<![CDATA[...]]>` 区间原样保留（含标记），区间外解码预定义实体与数字字符引用；
- 再按 `strip_whitespace` 处理。

实体只解码一次、CDATA 标记按字面保留，与修复路径对同类输入的解析结果一致。

## 7. `fix_xml_with_text_tags` 的两个子步骤

- `build_xml_tree(xml, text_tags=()) -> Node`：token 扫描、单次建树、同名拆分，返回 document 根 `Node`（算法见 design1.2.md 第 4、5 节）。
- `serialize_xml_tree(root: Node) -> str`：按 design1.2.md 第 8 节的序列化规则输出良构 XML。
- `fix_xml_with_text_tags(xml, text_tags)` 为两者的组合：`serialize_xml_tree(build_xml_tree(xml, text_tags))`。

两个子步骤均为公开函数，供需要树结构或自定义序列化的下游使用。

## 8. text_tag 内嵌 CDATA 块识别规则

纯文本标签内容中的 CDATA 块，当且仅当同时满足以下条件时被整块吸收，并在扫描层面保护内部文本：

1. 严格头：内容位置出现标准 `<![CDATA[`（大小写敏感）；
2. 严格尾：存在标准 `]]>` 结束标记，且位于本标签自身闭合标签之前。

被吸收块内的文本（包括同名、上级标签的原文）不参与边界判断，不会被误认为关闭标签；输出层面仍按普通文本转义。

变体起始写法（如 `<CDATA[`、`[CDATA[`、`<[CDATA[` 等）不满足严格头条件，不形成吸收块，按普通文本逐 token 处理，走普通纯文本标签的边界判断与回退分支；不存在严格尾标记或尾标记越界时同样回退。

CDATA 起始标签（开始标签后紧跟标准或兼容 CDATA 起始前缀）按 design1.2.md 第 7 节的规则处理，整体识别、三级关闭优先级与尾部残留清理均适用于变体前缀。

## 9. `get_xml_tag_text`

```
get_xml_tag_text(value, cdata_key='#text', list_sep='\n') -> str
```

- `None` 或不支持的类型 → 返回 `''`；字符串原样返回。
- dict → 返回 `cdata_key` 对应的值，键不存在时返回 `''`。
- list → 对各元素递归提取文本，过滤空串后用 `list_sep` 连接；全部为空时返回 `''`。

## 10. 兼容性与验证

- 字典输出格式保持 xmltodict 兼容语义：属性 `@` 前缀、`#text` 文本键、重复键转列表，以及 `force_list`、`force_cdata`、注释等选项行为一致。
- 快速路径 text_tag 子串提取的结果与修复路径对同类输入的解析结果一致。
- 测试的可解析性校验基于标准库 `xml.etree.ElementTree`；全量单元测试与 Hypothesis 随机测试覆盖快速路径、修复路径及两条路径的一致性。
