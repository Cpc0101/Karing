# AdGuard IOSWebExtension

AdGuard for iOS 的 WebExtension（Safari 网页扩展）。

## 开发

构建需要 node v22。

### 构建

- 单次构建：`yarn build`
- 监听构建：`yarn watch`

### 代码检查

`yarn lint`

### 测试

`yarn test`

### 调试

注意，你可以在桌面版 Safari 中用下面的方式调试这个扩展：

- 调试时可能不希望压缩产物，即在 [webpack.config.ts] 中设置
  `minimize: false`
- 在 [src/pages/background/adguard.ts] 中把 `mockNativeHost` 设为 `true`
- 用 `yarn build` 构建扩展
- 按[这里][installwebext]的说明在 Safari 中安装扩展
- 你还可以在内容脚本里开启详细日志：在 [src/pages/content/content.ts] 中把
  `verbose` 设为 `true`

[webpack.config.ts]: ./tools/bundle/webpack.config.ts
[src/pages/background/adguard.ts]: ./src/pages/background/adguard.ts
[installwebext]: https://developer.apple.com/documentation/safariservices/running-your-safari-web-extension#Temporarily-install-a-web-extension-folder-in-macOS-Safari
[src/pages/content/content.ts]: ./src/pages/content/content.ts

### 多语言的导入/导出

更新多语言文件的说明见 [readme](./tools/locales/README.md)。别忘了先安装 npm 依赖 `yarn install`。

---

[English version (README.en.md)](README.en.md)
