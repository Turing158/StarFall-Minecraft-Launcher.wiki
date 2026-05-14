[中文](#中文)

[English](#English)

---

## 中文

在主页面添加公告，需要先通过 “**{启动器当前路径}/SFMCL/SFMCL.json**” 中的`launcher`-`enableNotice`的值为`true`；

之后，就能通过 “**{启动器当前路径}/SFMCL/Notices.json**” 中添加公告；

json的格式为：
```
[
    {
        "title": "",
        "content": "",
        "icon": "",
        "source" : ""
    }
]
```
文件的解析包含以下规则：
1. `icon`字段可以为空或不写上去。
2. `source`为md文件的路径。如果`source`不为空并存在该路径文件，将会覆盖`content`字段的内容
3. 所有的文件路径可以是绝对路径，也可以是相对路径，但是不能出现这种路径：`/文件名.文件后缀`
4. `title`可以为空或不写上去。
5. 如果`source`不为空，并且`Title`不为空，则使用`Title`字段的值，如果`Title`为空，将会使用md文件的**第一行且去除语法的纯文本**来作为`Title`，如果无法将第一行去除语法的纯文本作为`Title`，那么将会使用md文件的文件名_(去除扩展名)_来作为标题
---

**示例**

json的格式为：
```
[
    {
        "title": "title",
        "content": "**content**"
    },
    {
        "title": "",
        "content": "*content*"
    },
    {
        "content": "*content*"
    },
    {
        "title": "title",
        "icon": "E:\\project\\StarFall-Minecraft-Launcher\\StarFallMC\\bin\\Debug\\net8.0-windows\\SFMCL\\ico.png",
        "content": "**content**"
    },
    {
        "icon": "./ico.png",
        "content": "**icon**"
    },
    {
        "icon": "../ico.png",
        "content": "**icon**"
    },
    {
        "title": "title",
        "source": "README.md"
    },{
        "icon": "./ico.png",
        "source": "README.md"
    }
]
```


## English

To add an announcement on the homepage, you first need to set the value of `launcher` - `enableNotice` in the file "**{Current Launcher Path}/SFMCL/SFMCL.json**" to `true`;

After that, you can add announcements via the file "**{Current Launcher Path}/SFMCL/Notices.json**";

The JSON format is as follows:
```
[
    {
        "title": "",
        "content": "",
        "icon": "",
        "source" : ""
    }
]
```
The file parsing follows the following rules:
1. The `icon` field can be left empty or omitted.
2. `source` refers to the path of an MD (Markdown) file. If `source` is not empty and the file exists at the specified path, it will overwrite the content of the `content` field.
3. The `title` field can be left empty or omitted.
4. If `source` is not empty:
   - If `Title` (note: the capitalization here is consistent with the original text; it is assumed to be the same field as the aforementioned `title`, possibly a formatting difference) is not empty, the value of the `Title` field will be used as the title;
   - If `Title` is empty, the **plain text of the first line of the MD file with syntax removed** will be used as the `Title`;
   - If the plain text of the first line (with syntax removed) cannot be used as the `Title`, the filename of the MD file (with the extension removed) will be used as the title.