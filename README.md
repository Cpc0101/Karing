<p align="center">
  <img src="https://cdn.adguard.com/public/Adguard/Common/Logos/ios.svg" width="300px" alt="AdGuard for iOS" />
</p>
<h3 align="center">iOS 上最先进的 Safari 内容拦截器与隐私保护工具</h3>
<p align="center">
  顶级 Safari 广告拦截、反跟踪保护与 DNS 隐私。
</p>

<p align="center">
  <a href="https://adguard.com/adguard-ios/overview.html">官网</a> |
  <a href="https://reddit.com/r/Adguard">Reddit</a> |
  <a href="https://x.com/AdGuard">X</a> |
  <a href="https://t.me/adguard_en">Telegram</a>
  <br/><br/>
  <a href="https://github.com/AdguardTeam/AdguardForiOS/releases"><img src="https://img.shields.io/github/release/AdguardTeam/AdguardForiOS/all.svg" alt="最新版本" /></a>
  <a href="https://agrd.io/ios"><img alt="App Store" src="https://img.shields.io/itunes/v/1047223162.svg"></a>
</p>
<br />
<p align="center">
<img src="https://user-images.githubusercontent.com/17472907/105178597-4b542000-5b39-11eb-86ed-136f0697bcec.png" width="250"> <img src="https://user-images.githubusercontent.com/17472907/105178604-4f803d80-5b39-11eb-9381-24682e06b8d8.png" width="250"> <img src="https://user-images.githubusercontent.com/17472907/105339304-93347f00-5bed-11eb-99b6-ab438b34eb34.png" width="250"> <img src="https://user-images.githubusercontent.com/17472907/105178609-50b16a80-5b39-11eb-9723-5179fb811b65.png" width="250"> <img src="https://user-images.githubusercontent.com/17472907/105339299-92035200-5bed-11eb-87ef-a7171432fe5d.png" width="250"> <img src="https://user-images.githubusercontent.com/17472907/105178607-5018d400-5b39-11eb-97d6-9dc792b28654.png" width="250">
</p>
<br />

AdGuard for iOS 是一款在 Safari 浏览器中提供顶级广告拦截能力的 App，同时提供额外的 Premium 功能，例如可配置的 DNS 设置、加密 DNS 支持（DoH、DoT、DNSCrypt）以及自定义的广告拦截订阅。想了解更多信息或下载 AdGuard for iOS，请[访问我们的官网](https://adguard.com/adguard-ios/overview.html)。

<br />

> **关于本仓库**
>
> 本仓库是 [AdguardTeam/AdguardForiOS](https://github.com/AdguardTeam/AdguardForiOS) **最新版本的源码快照**，取自分支 `version/v4.5`，对应上游 commit `9a58ef3`（v4.5.26）。为控制仓库体积，**不包含上游的提交历史**，全仓只有一个快照提交。
>
> - **范围**：仅 iOS 端工程（App 主体、Safari 扩展、Action Extension、Today Extension、YouTube Ads Action Extension 与 AdGuardSDK），可直接用 Xcode 打开 `AdguardSafariExtension-iOS.xcworkspace`
> - **许可证**：GPL-3.0，全文见 [COPYING](COPYING)
> - **界面语言**：上游自带的简体中文语言包（`zh-Hans.lproj`）已完整覆盖全部界面模块，编译出来即为中文界面，无需额外汉化
> - **本仓库的修改**：仅文档汉化（`README.md` 由 `README.en.md` 翻译而来），未改动任何源代码
> - **更新方式**：上游有新版本时，重新拉取快照覆盖即可；如需向上游反馈问题，请前往[上游 issue 区](https://github.com/AdguardTeam/AdGuardforiOS/issues)

<br />

- [参与贡献](#contribution)
  - [如何反馈问题](#issue)
  - [翻译 AdGuard](#contribution-translating)
  - [其他参与方式](#contribution-other)
  - [如何成为 Beta 测试者](#beta-tester)
- [如何构建](#how-to-build)

<br />

<a id="contribution"></a>

## 参与贡献

<a id="issue"></a>

### 如何反馈问题

你可以用 GitHub 来报告 bug 或提交功能建议。具体做法是打开[这个页面](https://github.com/AdguardTeam/AdGuardforiOS/issues)，点击 **New issue** 按钮。

> **注意：** 与过滤规则相关的问题（漏拦广告、误拦截等）请使用我们的[反馈工具](https://link.adtidy.org/forward.html?action=report&app=home&from=github)。

<a id="contribution-translating"></a>

### 翻译 AdGuard

如果你想参与 AdGuard 的翻译工作，请先了解我们的翻译项目：[点此查看](https://adguard.com/kb/miscellaneous/contribute/translate/program/)。

<a id="contribution-other"></a>

### 其他参与方式

如果你愿意以其他方式参与贡献，我们准备了[专门的页面](https://adguard.com/contribute.html)。

<a id="beta-tester"></a>

### 如何成为 Beta 测试者

你可以通过 TestFlight 参与 AdGuard for iOS 的 Beta 测试计划，相关信息都在[这个页面](https://adguard.com/beta.html?platform=ios)。

<a id="how-to-build"></a>

## 如何构建

### 安装 node v22 与 yarn

使用 [nvm](https://github.com/nvm-sh/nvm) 安装 node 22，构建 Web 扩展需要用到它。

```sh
nvm install 22
nvm alias default 22
npm install -g yarn
```

### 安装较新版本的 ruby

```sh
brew install ruby
```

把下面这行加到你的 `~/.zshrc` 中：

```sh
echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
```

### 准备工作

安装 Ruby bundler：

- `gem install bundler -v 2.3.9`

配置 bundler 把依赖装到本地目录：

- `bundle config set --local path '.bundle/vendor'`

然后执行 bundle install：

- `bundle install`

**重要：** 在运行 Fastlane 之前，你需要把 [App Store Connect API 密钥](https://docs.fastlane.tools/app-store-connect-api/#using-an-app-store-connect-api-key)放到 `fastlane/AuthKey.p8`。

之后就可以用类似下面的命令运行 Fastlane：

- `bundle exec fastlane [lane]`

注册你的设备：

- `bundle exec fastlane run register_device udid:"UUID" name:"设备名称"`

### 代码签名

注意：默认情况下这些命令只对 AdGuard 生效，不适用于 AdGuard Pro。
针对 AdGuard Pro 时，需要加上 `--env pro` 参数运行。

执行下面的命令来获取正确的签名证书：

- `bundle exec fastlane prepare`

### 可用的 Action

- `bundle exec fastlane tests` —— 运行测试
- `bundle exec fastlane build` —— 构建 App Store 版本

以下 Action 仅建议在 CI 中使用：

- `bundle exec fastlane adhoc` —— 构建 adhoc 版本（用于内部测试）
- `bundle exec fastlane increment` —— 递增构建号并提交到 git
- `bundle exec fastlane testflight_beta` —— 把之前构建的版本上传到 TestFlight

如果证书过期，你可能需要清除旧证书并重新生成：

```sh
bundle exec fastlane match nuke development
bundle exec fastlane match nuke distribution
bundle exec fastlane generate
```

为了让 fastlane 在 CI 环境中正常工作，我们使用 [spaceauth](https://docs.fastlane.tools/best-practices/continuous-integration/#use-of-application-specific-passwords-and-spaceauth)。

执行下面的命令生成 `FASTLANE_SESSION`，之后需要在 CI 服务器上使用它：

```sh
bundle exec fastlane auth
```

### 致谢

请访问[致谢页面](https://kb.adguard.com/miscellaneous/acknowledgments#ios)。

---

[English version (README.en.md)](README.en.md)
