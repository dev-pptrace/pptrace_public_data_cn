# PPTrace 公开数据

本仓库包含从 [pptrace.com](https://pptrace.com) 提取的公开数据，这是一个包含数百万人物及其关系的综合数据库。

## 关于

PPTrace 是一个协作平台，记录了以下知名人物之间的关系（包括但不限于）：
- 政治领导人和政府官员
- 商业家族和企业家
- 娱乐产业人物
- 皇室家族和历史人物
- 科学家和技术先驱
- 以及更多类别

本仓库提供按语言（英文/中文）和类别组织的结构化数据供公众使用。

## 仓库结构

```
├── en/                          # 英文数据
│   ├── British Leaders/
│   ├── Chinese High Officials/
│   ├── Entertainment Industry/
│   ├── Japanese Leaders/
│   ├── United States Leaders/
│   └── ...
└── zh/                          # 中文数据
    ├── 中共政治局家族/
    ├── 中国高官/
    ├── 娱乐圈/
    └── ...
```

## 使用方式

本数据**免费使用**，可用于研究、分析或任何其他目的。您可以：
- 直接在 GitHub 上浏览数据
- 克隆或下载仓库
- 在您的项目中使用数据
- 引用信息时请注明出处


### 数据示例: 刘少奇_家族.json
```
{
    "nodes": [
        {
            "birthday": "+1898-11-24T00:00:00Z",
            "descJa": "中華人民共和国の政治家",
            "nativeName": "刘绍选",
            "descZhhans": "第二任中华人民共和国主席，第一任全国人民代表大会常务委员会委员长",
            "gender": "male",
            "nameFr": "Liu Shaoqi",
            "lastModifier": "kim@pptrace.com",
            "descAr": "رئيس الصين",
            "oid": "Q16988",
            "source": "https://www.wikidata.org/wiki/Q16988",
            "uid": "7460992f48764d559a85c264d19ea7f5",
            "nameRu": "Лю Шаоци",
            "descFr": "homme politique chinois",
            "modified": "2025-11-27T10:43:43.418Z",
            "nameJa": "劉少奇",
            "image": "https://blog.pptrace.com/blogs/images/wiki_images/7460992f48764d559a85c264d19ea7f5.webp",
            "nameAr": "ليو شاوتشي",
            "nameZh": "劉少奇",
            "nameZhhans": "刘少奇",
            "nameEn": "Liu Shaoqi",
            "protectedLevel": 99,
            "nameKo": "류사오치",
            "descEn": "2nd President of the People's Republic of China (1898–1969)",
            "nationality": "Qing dynasty",
            "descZh": "第二任中華人民共和國主席，首任全國人民代表大會常務委員會委員長",
            "relationCount": 15,
            "descKo": "중화인민공화국의 제2대 국가주석 (1898–1969)"
        },
        {
            "birthday": "1901-03-16",
            "image": "https://blog.pptrace.com/img/No_image.svg",
            "nativeName": "刘少奇原配",
            "creator": "kim@pptrace.com",
            "descZhhans": "刘少奇原配",
            "gender": "",
            "nameZhhans": "刘周氏",
            "lastModifier": "rose@pptrace.com",
            "source": "https://zh.wikipedia.org/wiki/%E5%88%98%E5%B0%91%E5%A5%87",
            "nameEn": "Liu Zhoushi",
            "protectedLevel": "99",
            "uid": "6b9774b80353434d8e24442b0833dbf9",
            "descEn": "Liu Shaoqi's first wife",
            "createDateUTC": "2025-01-13T08:43:46.256Z",
            "nationality": "",
            "modified": "2025-07-11T09:15:18.212Z",
            "relationCount": 1
        },...,
    ],
     "edges": [
        {
            "source": "7460992f48764d559a85c264d19ea7f5",
            "target": "6b9774b80353434d8e24442b0833dbf9",
            "relation": "SPOUSE"
        },
        {
            "source": "7460992f48764d559a85c264d19ea7f5",
            "target": "130ed0219b7b46aca99d005c420b355b",
            "relation": "SPOUSE"
        },....
     ]
}
```
**中文说明：**

`刘少奇_家族.json` 文件是一个结构化的 JSON 文档，记录了中国领导人刘少奇及其家族成员的信息。文件包含一个“nodes”数组，每个节点描述一个人物，包括姓名（多语言）、性别、出生日期、图片链接、人物简介、唯一标识符、国籍、关系数量等字段，并附有来源、修改时间、保护等级等元数据。

**格式示例：**
- `nameEn`, `nameZh`, `nameZhhans` 等：多语言姓名。
- `descEn`, `descZh`, `descZhhans` 等：多语言简介。
- `birthday`：出生日期。
- `image`：人物图片链接。
- `relationCount`：关系数量。
- `source`：参考链接（如维基百科、Wikidata）。
- `uid`：唯一标识符。

**文件价值：**
该文件为刘少奇家族提供了详细、结构化、且多语言的数据，支持学术研究、家谱整理和历史分析。它便于知识图谱、可视化工具和多语言应用的集成，使本仓库成为历史学者、数据科学家和教育者的重要资源。

## 贡献

⚠️ **重要提示：请勿直接在此 GitHub 仓库中编辑数据。**

如果您想要：
- 添加新的人物或关系
- 更新现有信息
- 纠正错误
- 为数据库做出贡献

请访问 **[pptrace.com](https://pptrace.com)**，欢迎所有人编辑和贡献。

## 更新

本仓库会定期从 pptrace.com 更新最新数据，以确保您能获取最新信息。

## 许可

本数据按原样提供供公众使用。对于关键应用，请独立验证信息。

---

更多信息和贡献方式，请访问 [pptrace.com](https://pptrace.com)
