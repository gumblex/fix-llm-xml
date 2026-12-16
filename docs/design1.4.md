# `fix-llm-xml` 1.4 解析架构设计文档

本文描述 `parse_xml` 的解析架构：内置安全解析器、路径专属语法树、统一语义树、单一字典转换器以及相关公开 API。修复算法中的 token 扫描、关闭前瞻、属性修复、同名拆分和序列化规则见《`fix-llm-xml` 容错解析设计文档》（design1.2.md）；本文的数据模型章节是当前解析架构的权威说明。

## 1. 设计特性

1. **零第三方依赖**：语义解析基于标准库 `xml.parsers.expat`，修复与字典转换均由库内实现完成，运行时仅依赖标准库。
2. **安全解析**：禁止参数实体解析和实体声明，拒绝外部实体；不启用 namespace 处理，`ns:tag` 等名称保留原始前缀。
3. **路径专属语法树**：严格解析路径构建 `ParsedElement` 树，修复路径构建 `RepairNode` 树，各自只保存本路径需要的状态。
4. **统一语义归一化**：两条路径分别转换为只含 `Element`、`Text`、`Comment` 的语义树，路径差异在归一化阶段结束。
5. **单一字典转换器**：`DictConverter` 只负责公开选项和字典结构，不再处理源码回取、实体解码、文本标签模式、raw 文本或自闭合标签二次解析。
6. **text_tag 内容保护**：严格路径按 UTF-8 字节范围回取需要展平的文本标签内容；修复路径按纯文本或 CDATA 模式消费内容，不生成嵌套元素。
7. **公开接口类型明确**：公开函数完整标注参数和返回值；类型标注只描述契约，不引入运行时校验。

## 2. 总体架构

`parse_xml` 的处理链路如下：

```text
find_xml_document
        │
        ├── 严格解析成功
        │      ExpatParser
        │          → ParsedElement
        │          → _parsed_tree_to_document
        │
        └── expat.ExpatError
               _build_repair_tree
                   → RepairNode
                   → _repair_tree_to_document
                           │
                           ▼
                    Element 语义文档
                           │
                           ▼
                    DictConverter
                           │
                           ▼
                    Python 字典
```

严格解析和修复路径都只执行一次。修复路径直接归一化修复树，不经过“序列化后重新解析”；`fix_xml_with_text_tags` 则组合 `_build_repair_tree` 与 `_serialize_repair_tree` 输出良构 XML。

## 3. 数据模型

### 3.1 严格解析树

`ParsedElement` 表示 expat 已解析的元素：

- `name`：元素名，namespace 前缀原样保留；
- `attrs`：expat 已完成实体解码的属性值；
- `content`：由 `ParsedElement`、`Text`、`Comment` 组成；
- `content_start`、`content_end`：可选 UTF-8 字节偏移，用于文本标签的源码回取。

`Text` 保存 expat 已解码的字符数据。普通文本和 CDATA 内容都经字符数据回调进入 `Text`，相邻字符数据合并，不保留 CDATA 状态。`Comment` 只保存注释正文，不包含注释首尾标记。

源码范围语义：

- `content_start`：开始标签之后第一个子事件的字节位置；首个事件是标准 CDATA 起点时，回退到 `CDATA_START` 的起始字节；没有子事件时与 `content_end` 相同；
- `content_end`：结束元素事件的位置，即关闭标签的起始字节；
- 所有范围均基于 UTF-8 bytes，源码子串先按字节切片，再按 UTF-8 解码，避免字符位置与字节位置混用。

### 3.2 修复树

修复路径使用以下显式内容模型：

- `RepairNode`
  - `name`：元素名；
  - `attrs`：已标准化但尚未解码的属性值；
  - `parent`：父修复节点，用于关闭边界判断和同名拆分；
  - `content`：统一保存全部修复内容；
  - `mode`：内容处理模式。
- `RepairText`
  - `text`：修复文本；
  - `kind`：文本的序列化和归一化语义。
- `SelfClosingTag`
  - `name`：元素名；
  - `attrs`：已标准化但尚未解码的属性值。
- `Comment`
  - 保存规范化后的注释正文，与严格解析树和语义树复用。

`_RepairContent` 由 `RepairNode`、`RepairText`、`SelfClosingTag` 和 `Comment` 组成。修复节点不再同时维护属性、标准化标签字符串、`children`、`segments` 或路径标记。

`RepairMode` 定义节点内容模式：

| 模式 | 语义 |
|---|---|
| `STRUCTURE` | 普通结构节点，可包含子节点、文本、自闭合标签和注释 |
| `TEXT` | 纯文本标签，内容整体按文本规则消费 |
| `CDATA` | 开始标签后紧跟 CDATA 起始前缀，内容按 CDATA 起始标签规则消费 |

`RepairTextKind` 定义文本语义：

| 类型 | 序列化 | 归一化 |
|---|---|---|
| `SOURCE` | 按普通 XML 文本转义，保留合法实体引用 | 合法实体只解码一次 |
| `LITERAL` | 按普通文本转义，实体样式内容按字面处理 | 保持字面，不解码 |
| `CDATA` | 包装为 CDATA，并安全处理内部结束序列 | 保持字面，不解码 |

`LITERAL` 用于纯文本标签内被整体吸收的严格 CDATA 块，文本包含完整首尾标记。变体 CDATA 前缀和标签样式文本不属于该类型，按 `SOURCE` 处理。

### 3.3 扫描期状态

以下状态只存在于修复建树期间，不进入最终修复树：

- `Token`：扫描得到的标签类型、名称和源码范围；
- `RepairFrame`：当前打开节点及其内容起始位置 `content_pos`；
- `auto_closed`：以节点身份为键的集合，记录建树期间自动关闭的节点。

`auto_closed` 由 `_build_repair_tree` 维护，并供 `_split_auto_closed_same_name` 使用。扫描结束后，修复树只保留结构、内容和模式语义。

### 3.4 统一语义树

统一语义树由以下类型组成：

- `Element`
  - `name`；
  - `attrs`：已完成实体解码的属性值；
  - `content`：仅包含 `Element`、`Text`、`Comment`；
- `Text`：路径语义已经确定的文本；
- `Comment`：注释正文。

语义树不包含文本标签模式、CDATA 状态、源码偏移、来源路径、修复扫描位置、实体保留方式或解码标记。

## 4. 内置安全解析器

`ExpatParser` 负责从良构 XML bytes 构建严格解析树。

### 4.1 安全配置

- `ParserCreate()` 不传 `namespace_separator`，元素名和属性名中的 namespace 前缀原样保留；
- `SetParamEntityParsing(XML_PARAM_ENTITY_PARSING_NEVER)` 禁止参数实体解析；
- `EntityDeclHandler` 抛出 `expat.ExpatError`，实体声明不会生效；
- `ExternalEntityRefHandler` 拒绝外部实体引用，不加载外部资源。

### 4.2 事件与解析树

解析器注册以下回调：

- `StartElementHandler`：创建 `ParsedElement` 并记录父元素内容起点；
- `EndElementHandler`：弹出元素并记录内容终点；
- `CharacterDataHandler`：记录并合并已解码文本；
- `StartCdataSectionHandler`：校正标准 CDATA 标记的源码起点，不维护 CDATA 内容状态；
- `CommentHandler`：仅在 `process_comments=True` 时注册并记录注释。

`parse(source)` 初始化名为 `document` 的根元素和元素栈，对完整 UTF-8 bytes 调用一次 `Parse(source, True)`，返回严格解析树。注释只有在解析器实际记录后才会参与文本标签的源码回取判断。

## 5. 修复路径

### 5.1 建树

`_build_repair_tree(xml, text_tags)` 通过一次容错扫描构建修复树：

1. `_scan_tokens` 一次扫描输入，生成 token 列表、按标签名索引的关闭位置以及标签解析缓存；
2. 建树器使用 `RepairFrame` 维护打开节点和内容位置；
3. 普通结构内容、纯文本标签和 CDATA 起始标签分别按 `RepairMode` 处理；
4. 注释保存为 `Comment`，结构内容中的自闭合标签保存为 `SelfClosingTag`；
5. 未匹配关闭、隐式关闭和输入末尾关闭继续遵循既有边界规则；
6. 自动关闭节点由 `auto_closed` 集合记录，随后执行同名拆分。

`SelfClosingTag` 不属于 `RepairNode`，因此不会参与隐式关闭节点的同名拆分。

### 5.2 序列化

`_serialize_repair_tree(node)` 按修复内容类型直接输出：

- `RepairNode`：输出标准化开始标签、递归内容和关闭标签；
- `SelfClosingTag`：输出标准化自闭合标签；
- `Comment`：输出标准注释包装；
- `SOURCE`：转义普通文本中的非法字符并保留合法实体引用；
- `LITERAL`：按普通文本转义，实体样式内容不保留；
- `CDATA`：输出 CDATA 包装，并安全拆分内部结束序列。

CDATA 模式的空节点输出空 CDATA 块。其他模式不为空文本创建内容项。

`fix_xml_with_text_tags(xml, text_tags)` 是公开修复入口，内部组合：

```python
_serialize_repair_tree(_build_repair_tree(xml, text_tags))
```

树的构建与序列化属于私有实现，不作为公开 API。

## 6. 两条路径的归一化

### 6.1 严格解析路径

`_parsed_tree_to_document(document, text_tags, source)` 归一化严格解析树：

- 属性值和普通文本由 expat 完成解码，归一化时直接复制；
- 普通元素递归转换为 `Element`；
- 注释转换为统一 `Comment`；
- 文本标签按第 9 节规则决定是否从源码回取。

`_parsed_element_to_document(node, text_tags, source)` 对单个元素执行上述转换。

### 6.2 修复路径

`_repair_tree_to_document(node)` 归一化修复树：

- 修复节点递归转换为 `Element`；
- 属性值执行一次合法实体解码；
- `SOURCE` 文本执行一次合法实体解码；
- `LITERAL` 和 `CDATA` 文本保持字面；
- `SelfClosingTag` 转换为空 `Element`，其属性值执行一次合法实体解码；
- `Comment` 直接进入语义树。

归一化完成后，两条路径都只向 `DictConverter` 提供统一语义树。

## 7. 字典转换器

`DictConverter` 只处理公开选项和字典结构。

| 选项 | 默认值 | 语义 |
|---|---|---|
| `strip_whitespace` | `True` | 文本与注释去除首尾空白 |
| `process_comments` | `False` | 注释写入 `comment_key` 对应键 |
| `force_list` | `False` | `True` 时所有标签键恒为列表；为标签名集合时仅命中标签生效 |
| `force_cdata` | `False` | `True` 时所有纯文本元素输出 `{cdata_key: text}`；为标签名集合时仅命中标签生效 |
| `attr_prefix` | `'@'` | 属性键前缀 |
| `cdata_key` | `'#text'` | 文本键名 |
| `comment_key` | `'#comment'` | 注释键名 |

转换规则：

1. `convert(document)` 检查顶层恰好存在一个 `Element`，否则返回 `None`；
2. `_convert` 遍历元素内容并合并文本；
3. `_attrs_item` 生成带 `attr_prefix` 的属性项；
4. `_push` 处理重复键转列表和 `force_list`；
5. `_finalize` 处理空白、`force_cdata`、文本键和空元素；
6. `_should_force` 统一处理布尔值或标签名集合选项；
7. 注释仅在 `process_comments=True` 时进入结果；
8. 空元素无属性、无文本且无子项时输出 `None`；
9. 带属性、注释或子元素的元素输出字典，纯文本元素默认输出字符串。

转换器不接收 `text_tags` 或源码，也不判断实体解码、CDATA、文本标签、raw 文本或自闭合标签。

## 8. `parse_xml` 流程

```python
xml_str = find_xml_document(s, root, with_tag=True)
if not xml_str:
    return None

text_tags_set = set(text_tags or [])
source = xml_str.encode('utf-8')

try:
    parsed = ExpatParser(
        process_comments=process_comments
    ).parse(source)
except expat.ExpatError:
    document = _repair_tree_to_document(
        _build_repair_tree(xml_str, text_tags_set)
    )
else:
    document = _parsed_tree_to_document(
        parsed, text_tags_set, source
    )

return DictConverter(
    strip_whitespace=strip_whitespace,
    process_comments=process_comments,
    force_list=force_list,
    force_cdata=force_cdata,
    attr_prefix=attr_prefix,
    cdata_key=cdata_key,
    comment_key=comment_key,
).convert(document)
```

- 合法 XML 优先走严格解析；
- 只有严格解析抛出 `expat.ExpatError` 时才进入单次修复；
- 修复路径直接使用原始 `xml_str` 建树，不增加序列化或再次解析；
- 顶层元素数不等于 1 时返回 `None`；
- 公开选项只传入 `DictConverter`。

## 9. 文本标签与 CDATA 语义

### 9.1 严格路径的文本标签

元素名位于 `text_tags`，且其内容包含解析元素或已记录注释时，使用 `source[content_start:content_end]` 回取原始内容并替换为单个 `Text`：

- 源码范围按 UTF-8 bytes 切片后解码；
- 标准 CDATA 区间连同首尾标记按字面保留；
- CDATA 区间之外只解码一次合法实体；
- 随后由字典转换器按 `strip_whitespace` 处理。

注释是否参与触发条件取决于 `process_comments`：解析器未记录注释时，注释不会触发源码回取；解析器记录注释时，源码回取会保留注释原文。这一行为保证文本标签内的结构或注释不会泄漏为嵌套字典项。

### 9.2 修复路径的文本标签

纯文本标签以 `RepairMode.TEXT` 消费：

- 内部标签、注释和自闭合标签样式内容按文本边界规则处理，不生成子元素；
- 同时满足严格头和严格尾的 CDATA 块保存为 `LITERAL`；
- 变体 CDATA 前缀、标签样式文本和不完整 CDATA 块按 `SOURCE` 或既有边界回退规则处理；
- 归一化后文本标签只包含语义文本。

### 9.3 CDATA 起始标签与原生 CDATA

开始标签后紧跟标准或白名单内的兼容 CDATA 起始前缀时，节点使用 `RepairMode.CDATA`，并按 CDATA 起始标签的关闭优先级消费内容。结构内容中的标准原生 CDATA 块保存为 `RepairTextKind.CDATA`。

CDATA 内容不做实体解码。序列化时，内部的 CDATA 结束序列被安全拆分；归一化时，CDATA 内容保持字面。

## 10. 公开 API 与类型契约

### 10.1 `find_xml_document`

```python
def find_xml_document(
    s: str,
    root: str,
    with_tag: bool = False,
    cdata: bool = False,
) -> Optional[str]:
```

从混杂文本中定位指定根标签。`with_tag=True` 时包含根标签；`cdata=True` 时要求内容使用 CDATA 包装。未找到开始标签时返回 `None`；未找到关闭标签时返回开始标签之后的剩余内容。

### 10.2 `parse_xml`

```python
def parse_xml(
    s: str,
    root: str,
    text_tags: Optional[Iterable[str]] = None,
    strip_whitespace: bool = True,
    process_comments: bool = False,
    force_list: Union[bool, Collection[str]] = False,
    force_cdata: Union[bool, Collection[str]] = False,
    attr_prefix: str = '@',
    cdata_key: str = '#text',
    comment_key: str = '#comment',
) -> Optional[Dict[str, Any]]:
```

定位根文档，按严格路径或修复路径归一化，再转换为字典。解析失败或顶层元素数不为 1 时返回 `None`。

### 10.3 `fix_xml_with_text_tags`

```python
def fix_xml_with_text_tags(
    xml: str,
    text_tags: Iterable[str] = (),
) -> str:
```

通过修复树完成容错建树和序列化，返回良构 XML。

### 10.4 `get_xml_tag_text`

```python
def get_xml_tag_text(
    value: Any,
    cdata_key: str = '#text',
    list_sep: str = '\n',
) -> str:
```

从字符串、字典、列表或其他值中提取文本：

- `None` 或不支持的类型返回空字符串；
- 字符串原样返回；
- 字典返回 `cdata_key` 对应值；
- 列表递归提取，过滤空结果后以 `list_sep` 连接。

## 11. 实体、属性与安全语义

- 严格路径中的文本和属性由 expat 完成一次解码；
- 修复路径中的 `SOURCE` 文本和属性由归一化函数完成一次合法实体解码；
- 合法实体包括五个预定义实体和数字字符引用；
- 无法构成合法实体的 `&` 不会被展开；
- 自定义实体声明不会生效，外部实体不会被加载；
- `LITERAL` 和 `CDATA` 内容不做实体解码；
- 文本标签源码回取只在 CDATA 区间之外解码实体；
- namespace 前缀在元素名和属性名中保持原样。

两条路径对合法实体均只解码一次，不发生二次解码。

## 12. 兼容性与验证

- 字典输出保持属性前缀、文本键、注释键、重复键转列表、`force_list` 和 `force_cdata` 的既有语义；
- 严格路径与修复路径对同类输入保持文本标签、实体和 CDATA 规则一致；
- 修复输出继续满足良构、可解析、幂等、文本可恢复、属性标准化和同名拆分等约束；
- 单元测试覆盖严格解析、安全限制、字典选项、文本标签、CDATA、属性修复、注释和实体语义；
- Hypothesis 测试覆盖随机良构与损坏输入，并验证修复输出可解析、良构输入不变、修复幂等及文本内容不丢失；
- 可解析性验证使用标准库 `xml.etree.ElementTree`。

验证命令：

```bash
python -mpytest -q
python -mpyflakes fix_llm_xml.py test/test_xml_example.py
git diff --check
```
