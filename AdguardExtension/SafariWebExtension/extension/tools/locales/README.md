## 多语言脚本

### 用法概要
```
yarn locales [download | upload | renew | validate | info]
```

- `download` —— 下载、保存并校验翻译；默认下载**全部**语言，然后执行 `validate --min`；也可以指定语言：
  - **-l**、**--locales** —— 指定空格分隔的语言列表
    - **<list_of_locales>...** —— 要下载的语言

- `upload` —— 上传基础语言（base locale）

- `renew` —— 重建基础语言

- `validate` —— 校验各语言翻译（默认校验**全部**语言）：
  - **-R**、**--min** —— 检查所有语言的严重错误，以及必需语言的翻译完成度
  - **-l**、**--locales** —— 指定空格分隔的语言列表
    - **<list_of_locales>...** —— 要校验的语言

- `info` —— 显示未使用的基础语言字符串和各语言翻译完成度；等价于默认的 `-N -s`，两项也可单独使用：
  - **-N**、**--unused** —— 查看未使用的基础语言字符串
  - **-s**、**--summary** —— 查看所有语言的翻译完成度

### 示例
```
// 下载并保存全部语言
yarn locales download
// 只下载 ja 和 ru 两种语言
yarn locales download --locales ja ru

// 上传基础语言字符串
yarn locales upload

// 重建基础语言
yarn locales renew

// 校验全部语言
yarn locales validate
// 检查所有语言的严重错误，以及我们需要的语言的翻译完成度
yarn locales validate --min
// 只校验 es、ja、ru 三种语言
yarn locales validate -l es ja ru
// 严重错误校验
yarn locales validate -X

// 查看翻译完成度与未使用字符串
yarn locales info
```

下载完成后，语言文件会出现在 `src/_locales/` 目录下。

必需语言清单和其他输入数据位于 `tools/locales/locales.json`（具体路径以仓库为准）。

---

[English version (README.en.md)](README.en.md)
