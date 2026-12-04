# App 本地化

项目里的字符串分两类：

1) 通过 `ACLocalizedStrings()` 函数取得的字符串
2) `.storyboard` 文件里用到的字符串

第一类字符串由我们手动加进 `.strings` 文件（`Localizable.strings`）。
`.storyboard` 文件对应的 `.strings` 文件由 `localization.py` 脚本生成。

我们以 `en`（英文）作为基础语言。

我们还用 `localization.py` 把字符串导入/导出到[远程本地化服务](https://crowdin.com/project/adguard-applications)。

### 前置条件

```
sudo pip3 install requests
```

### 导出字符串到本地化服务的步骤

1) 从 `.storyboard` 文件生成 `.strings` 文件

`python3 localization.py -s`

2) 用 `git diff` 检查有没有垃圾字符串或误删的字符串

3) `git commit`

4) 从本地化服务导入字符串

`python3 localization.py -i`

5) 用 `git diff` 检查，并把我们的字符串与远程服务的字符串合并

6) 把字符串从 **.strings** 导入回 **.storyboard** 文件。这一步是必要的，可以避免第一步的改动被错误覆盖

`python3 localization.py -x`

7) 把英文字符串导出到远程服务器

`python3 localization.py -e`

### 从远程本地化服务器导入字符串的步骤

1) 只从远程服务器导入英文字符串

`python3 localization.py -i`

2) 观察 `git diff`，确认没有忘记把新字符串导出到远程服务器

3) 如果发现有未导出的字符串，必须先把它们与远程服务器的字符串合并

4) 导入全部本地化文件

`python3 localization.py -i -l all`

5) 在第三步提交并 push，必须把结果文件导出到远程服务器

6) 如果第三步发现了新字符串，必须把这些文件导出到远程服务器

## 如何使用 localization.py

### 依赖

需要 python3，并安装 ['requests' 包](https://2.python-requests.org/en/master/user/install/)

### 用法

`python3 localization.py command arguments`

可用命令：

 -e --export —— 导出字符串

 -i --import —— 导入字符串

 -s --generate-strings —— 从 `.storyboard` 文件生成字符串过滤器

 -x --update-xibs —— 用 `.strings` 文件里的字符串更新 `.storyboard` 文件

 -c --check-translations-coverage —— 检查每种语言的翻译完成百分比

 -d --get-missing-strings-diff —— 取得每种语言缺失的字符串键

参数：

-l --lang —— 导出或导入的目标语言。单语言可写 `en`、`ru` 等，全部语言写 `all`，默认值为 `en`。**注意：只有在你完全清楚后果时才使用 `-export -lang all`。**

--dry-run —— 试运行。不导出/导入任何文件，也不改动 `.strings` 与 `.storyboard` 文件

---

[English version (readme.en.md)](readme.en.md)
