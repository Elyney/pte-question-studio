# PTE 专项训练室：题库导入格式 v1

适用网页：`PTE_专项训练室_可导入题库版.html`。题库与学习进度分离：题库用 `pte-bank`，进度继续用原 `pte-unified-20261228` 等兼容格式。后续将新 PDF、Excel、Word、截图或纯文本等交给助手，整理成 UTF-8 JSON（扩展名 .json）后通过「题库管理 / 导入」添加，不需修改 HTML。该网页支持以下 15 种已有题型；新增未支持题型或新练习机制需另改网页。

## 1. 通用结构

```json
{
  "format": "pte-bank",
  "version": 1,
  "name": "机构名 + 日期 + 题型",
  "kind": "update",
  "banks": {
    "WFD": [
      {
        "id": "WFD-EXAMPLE-001",
        "title": "示例",
        "text": "The lecture will begin in ten minutes.",
        "zh": "讲座将在十分钟后开始。",
        "source": "自编格式示例（非预测题）",
        "sourceId": "示例 1",
        "prediction": false
      }
    ]
  }
}
```

- `format` 必须为 `pte-bank`，`version` 必须为数字 1。`banks` 是按题型代码分组的对象，允许一次包含多个题型，也可只含一个。
- `kind` 新增/更新包用 `update`。仅完整旧库或网页导出的完整备份用 `base`（保留原有题号及原库不同 ID 的记录）。
- 每题必填 `id`、`text`（原题/原文；DI 可为标题）；`id` 全库唯一、稳定，使用 ASCII 英文数字、连字符、下划线、点或冒号，最长 200 字符。建议用题型 + 机构标识 + 原题号；不要为同一题每周重新编号。不同机构同号不一定同题。
- 可选通用字段：`title` 标题、`zh` 中文、`ref` 参考答案（字符串）、`refzh` 参考答案中文、`note` 原资料点评、`explain` 中文解析、`source` 来源、`sourceId` 来源题号（字符串）、`page` PDF 页码（数字）；`high`、`prediction`、`new`、`added` 等为布尔值。
- 源资料不全时标 `reviewOnly:true`，保留实际已有材料并在 `note` 标明缺失。不得伪造原始答案、图片、干扰项或声称合成语音为原音频。

## 2. 每个题型的额外字段

| 题型代码 | text 字段 | 附加字段 |
|---|---|---|
| RA | 朗读原文 | zh 可选 |
| RS | 完整句子 | zh 可选 |
| DI | 图表标题 | `images` 非空数组（PNG/JPEG/WebP/GIF base64 data URL）；`ref` 参考描述可选；无原图则 `reviewOnly:true` |
| RTS | 情景题干 | `ref` 示例回应、zh 可选 |
| ASQ | 问句 | `ref` 答案必填；多个可接受答案可用 `/` 分隔；refzh 可选 |
| SGD | 完整讨论稿 | `ref` 摘要可选；建议每位说话者用 `F1:`、`M1:`、`M2:` 等开头另起行 |
| RL | 讲座原文 | ref、zh 可选 |
| SWT | 阅读原文 | ref 为单句参考摘要 |
| WE | 完整作文题干 | `hints` 六项中英观点（见下）；ref 可选 |
| FIBRW | 阅读填空原文 | `blank` 用 `___` 表示空格；`ans` 字符串数组；`options` 二维数组，每空对应一组选项；explain 可选 |
| FIBR | 阅读填空原文 | `blank` 同上；`ans` 字符串数组；`options` 一维数组，全部备选词；explain 可选 |
| RO | 段落原文 | `parts` 对象，键为字符串段落编号；`order` 字符串数组，正确编号顺序，须恰好覆盖全部段落 |
| WFD | 完整句子 | zh、note 可选 |
| SST | 听力原文 | ref 为参考摘要 |
| FIBL | 完整听力原文（不挖空，用于语音） | `blank` 挖空文本；`ans` 按空格顺序的字符串数组 |

FIB 所有答案数量必须与 `blank` 中 `___` 的数量一致；FIBRW/FIBR 缺完整选项但有答案时，可以设 `inputFallback:true` 使用输入填空。图片直接写入 JSON 的 `images` 数组，以便离线使用；不可用外部网页 URL 代替。听力题使用网页现有 TTS 功能。

### WE 示例（实际文件为错题本原表）

```json
{
  "id": "WE-XJ-5",
  "title": "Transportation Networks",
  "text": "With cities expanding, governments should look forward to creating better networks of public transport available for everyone rather than building more roads for vehicle owning population. To what extent do you agree or disagree?",
  "sourceId": "WE #5",
  "hints": {
    "stance": {"en":"Prioritise public transport","zh":"优先发展公交"},
    "v1": {"en":"Public transport serves people who cannot drive.","zh":"公交服务无法开车的人。"},
    "v2": {"en":"It can reduce congestion on existing roads.","zh":"它能缓解现有道路拥堵。"},
    "introOpp": {"en":"Building more roads better serves drivers.","zh":"多修路更能满足司机需求。"},
    "bodyOpp": {"en":"Some people must drive.","zh":"有些人必须开车。"},
    "however": {"en":"However, fewer optional car trips leave more road space for them.","zh":"但减少非必要驾车，能给他们留出更多道路空间。"}
  }
}
```

若有 `hints`，六个键必须齐全，各自有非空 `en` 与 `zh`。未整理观点的 WE 可暂不提供 `hints`，仍可写作文。观点与反方必须针对原题要求，不能强行套用不适合题型的模板。

## 3. 导入规则

- 导入先对整份文件进行校验，任何题目不合格式则不修改当前题库。多个文件可一次选择。
- 新增包按题型与关键练习内容比对；只对完全一致（仅做 Unicode/空白标准化）的内容自动合并。不同 ID 的相同内容保留已存在的 ID，合并非空补充资料；原题库 ID 不重编号。
- 同 ID 但练习内容不同则生成带稳定内容哈希的版本 ID，保留原题；不同词句、不同答案、不同空位或图片不会被简单合并。近义改写、答案相近、仅图片相似，不自动判断为同题。
- 更新包如有新的非空参考资料，会覆盖同题对应字段；原有高频/预测等布尔标记采用并集。完整题库包保留各旧 ID，不以内容相同强行去重。
- 学习记录、题型进度、错题标记仍按 ID 存储；题库导入不删除记录。为了保留历史记录，已有题目不自动删除；题库内容更新与进度导入是两个按钮。
- 题库保存在浏览器 IndexedDB，原进度仍用 localStorage。不同设备首次需各导入题库 JSON，再导入进度；进度文件不含图片、题库或 WE 草稿。清理浏览器数据、改路径、换浏览器可能需要重新导入。手机若无法持久缓存，网页会提示，保留原始 JSON 以便重导。

## 4. 今后交给助手的请求示例

> 按 PTE 题库导入格式 v1 整理附件，保留原题和来源，标记缺失资料，不编造答案。输出 UTF-8 JSON，kind 为 update，题号保持稳定，供专项训练室直接导入。若有旧库可查则先比对；无法取得旧库时说明，仅按导入端规则去重。
