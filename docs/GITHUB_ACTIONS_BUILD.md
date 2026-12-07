# 用 GitHub Actions 云端编译并签名 IPA

不需要 Mac。Fork 本仓库（或把代码放到你自己的 GitHub 仓库，公开即可），配好几个 Secrets，点一下按钮，GitHub 的 macOS 云主机就会用**你自己的免费 Apple 开发者账号**编译并签名出 IPA，然后传到手机用 SideStore 安装、自动续签。

签名用的是社区成熟方案 **fastlane**（`cert` + `sigh` + `gym`）：用你的 Apple ID 登录苹果开发者后台，自动创建开发证书、注册设备、生成描述文件，再手动签名打包。免费账号描述文件 7 天过期是苹果的限制，到期由 SideStore 自动续签，不影响构建。

## 费用与安全

**费用：公开仓库零成本。** 公开仓库使用 GitHub Actions 完全免费，macOS runner 也一样，没有分钟数限制。「每月 2000 分钟额度、macOS 按 10 倍计费」只针对**私有**仓库，公开 fork 不受此约束，随便构建。

**安全：公开仓库同样安全。** 仓库 Secrets 加密存储、保存后任何人（包括你自己）都无法在网页上回读；GitHub 不会把 secrets 提供给来自 fork 的 Pull Request 所触发的 workflow，外人无法通过提 PR 偷走你的 `FASTLANE_SESSION`。只需守住两条常识：

- 别把 `FASTLANE_SESSION` 写进代码、issue、评论或日志——它泄露等于 Apple ID 被盗；
- 合并外部 PR 前，确认它没有改动 `.github/workflows/` 下的文件。

## 一、准备仓库（公开即可）

1. 直接 **Fork** 本仓库，或把代码 push 到你自己的公开仓库：

```bash
git clone <本仓库地址> qiongtu && cd qiongtu
git remote set-url origin git@github.com:<你的用户名>/<你的仓库名>.git
git push -u origin <包含 CI 的分支名>:main
```

2. **Fork 来的仓库要先手动启用一次 Actions**：打开你 fork 仓库的 **Actions** 标签页，GitHub 会显示一个提示条，点其中的绿色按钮（"I understand my workflows, go ahead and enable them"）即可。只点这一次，之后 Run workflow 按钮才会出现。自己新建（非 fork）的仓库没有这一步。

## 二、配置 Secrets

在仓库页面 **Settings → Secrets and variables → Actions → New repository secret** 逐个添加：

| Secret 名称 | 必填 | 用途 | 怎么获取 |
|---|---|---|---|
| `APPLE_ID` | 必填 | 你的 Apple ID 邮箱，fastlane 用它登录苹果开发者后台 | 就是你的 Apple ID 邮箱 |
| `FASTLANE_SESSION` | 推荐 | Apple ID 的登录会话令牌（开了双重认证的账号必须用这个） | 见下方「获取 FASTLANE_SESSION」 |
| `APPLE_ID_PASSWORD` | 可选 | Apple ID 密码。开了双重认证时单独密码登录不了，只是备用 | 你的 Apple ID 密码 |
| `TEAM_ID` | 可选 | 你的（个人）团队 ID，决定证书和描述文件归属。留空则 workflow 登录账号自动列出所有 team，选用你的 Personal Team 并把 team_id 打印在日志里 | 登录 [developer.apple.com/account](https://developer.apple.com/account) → Membership details → **Team ID**（10 位字母数字）。免费账号页面上往往没有 Membership details、看不到 Team ID——看不到就直接留空，构建后到「fastlane 编译并签名」步骤的日志里搜 `TEAM_ID 自动探测结果`，拿到后建议填回 secret |
| `BUNDLE_ID` | 必填¹ | 换成你自己的 Bundle ID，例如 `com.zhangsan.qiongtu` | 自己起一个全球唯一的反域名，别用作者的 `com.taoo.xiutu` |
| `DEVICE_UDID` | 可选 | 你 iPhone 的 UDID，填了 workflow 会自动把设备注册进描述文件 | 见下方「获取 DEVICE_UDID」 |

¹ 也可以不设 secret，改为每次手动触发 workflow 时在输入框里填 `bundle_id`。

### 获取 FASTLANE_SESSION

在你自己的电脑（Windows / Mac / Linux 都行）上：

```bash
# 需要 Ruby 3.x。macOS 自带 Ruby 也能用；Windows 可用 RubyInstaller
gem install fastlane
fastlane spaceauth -u 你的AppleID邮箱
```

过程中会要求输入密码，然后苹果会给你的受信任设备发 6 位验证码，输入后终端会输出一段：

```
Pass the following via the FASTLANE_SESSION environment variable:
eyJhbGciOiJBMjU2R0NN.....（很长的一整段）
```

把**整段**（从 `ey...` 开始到结束）原样粘贴为 `FASTLANE_SESSION` secret 的值。

注意：

- 这个令牌相当于你 Apple ID 的登录态，**务必只放在仓库 Secrets 里**（公开仓库的 Secrets 同样加密且不可回读），不要写进代码、issue 或评论。
- 有效期通常几周到一个月。workflow 报 401 / unauthorized / session expired 之类错误时，重新跑一遍 `spaceauth` 更新 secret 即可。

### 获取 DEVICE_UDID

- **最简单**：如果你已经装了 SideStore，SideStore / AltServer 安装流程里就能看到本机 UDID；
- **有 Mac**：iPhone 连 Mac，访达里选中设备，点一下「序列号」会切换显示 UDID，右键拷贝；
- **Windows**：装 iTunes 后设备页面点「序列号」切换显示 UDID。

如果你的设备之前已经用**同一个 Apple ID** 通过 SideStore / AltStore / Xcode 安装过应用，设备其实已经注册过了，这个 secret 可以不填——workflow 生成描述文件时会包含所有已注册设备。

## 三、触发构建

仓库页面 **Actions → 构建 iOS IPA → Run workflow**：

- `bundle_id` 输入框留空就用 `BUNDLE_ID` secret；临时想换一个就填在这里。
- 点 **Run workflow**，等 15–25 分钟。

## 四、下载 IPA

构建完成后，打开这次 workflow run 的详情页，拉到最下面 **Artifacts → Qiongtu-IPA**，下载解压就是 `Qiongtu.ipa`。Artifact 保留 90 天。

## 五、用 SideStore 安装和自动续签

首次安装 SideStore 需要借助一次电脑（之后就不再需要了）：

1. 按 [SideStore 官方文档](https://docs.sidestore.io/) 用电脑把 SideStore 装进手机（Windows 用 AltServer/SideServer，Mac 用 AltServer），用的 Apple ID 必须和 workflow 里的 `APPLE_ID` 是同一个。
2. 把 `Qiongtu.ipa` 传到手机「文件」App（iCloud 云盘、邮件、AirDrop 都行）。
3. 打开 SideStore → **My Apps → 左上角 +** → 选择这个 IPA。SideStore 会用你的 Apple ID 重新签名并安装（免费账号同时最多装 3 个这类应用，占 10 个周度 App ID 名额里的 1 个）。
4. 之后 SideStore 会在描述文件 7 天到期前自动续签。保持 LocalDevVPN（SideStore 自带的 VPN 配置）开启，隔几天打开一次 SideStore 即可。

> 其实 SideStore 安装时会自己重新签名，所以你也可以只把 IPA 交给它。workflow 里预先签好名的好处是：IPA 在已注册设备上也可以直接用 Xcode / Apple Configurator 安装，且构建过程顺带验证了证书、描述文件、Bundle ID 全都有效。

## 六、常见问题

**构建报错「maximum number of certificates」/「You already have a current Apple Development certificate」**
免费账号的 Apple Development 证书有数量上限。去 [证书管理页](https://developer.apple.com/account/resources/certificates/list) 把不认识的、旧的 Development 证书 Revoke 掉，再重跑。

**构建报错 401 / Unauthorized / session expired / Invalid username and password combination**
`FASTLANE_SESSION` 过期了，重新 `fastlane spaceauth` 生成并更新 secret。只配了 FASTLANE_SESSION 没配密码时，session 过期后 fastlane 会回退尝试密码登录，这时报的就是"密码错误"——不是密码真的错了，更新 session 即可。

**构建报错「Could not find App ID」或签名后装不上，提示设备不受信任**
描述文件里没有你的设备。检查 `DEVICE_UDID` 是否填对并重跑（workflow 会自动注册设备并重新生成描述文件）。免费账号可注册的设备数量很少，注意别到处乱填。

**报错说 Bundle ID 已被占用**
免费账号每 7 天最多创建 10 个 App ID，且 Bundle ID 全球唯一。换一个你自己的（如 `com.你的拼音.qiongtu`）再跑。

**想锁定 Xcode 版本**
workflow 默认用 runner 镜像里的最新正式版 Xcode。如果新版编译出问题，编辑 `.github/workflows/build-ios.yml`，把 `xcode-version: latest-stable` 改成具体版本，如 `"16.4"`。

**AI 功能不能用**
和签名无关——AI 功能需要你自己在各平台申请 API Key 填进 App，见仓库 README。

## 技术细节（可以不看）

- 工程单 target `XiuTu`，scheme 已共享在 `XiuTu.xcodeproj/xcshareddata/xcschemes/`。
- iOS 17+，工程开了 Mac Catalyst；workflow 用 `-destination generic/platform=iOS` 只编 iOS 切片。
- 签名方式为手动签名：`cert` 建开发证书 → `register_devices` 注册设备 → `sigh`（`development: true, force: true`）生成描述文件 → `gym` archive 后以 `development` 方式导出 IPA。所有签名参数通过 `xcargs` 覆盖，不改动工程文件；Bundle ID、Team ID、build 号（取 GitHub run 编号）都是运行时注入。
- 逻辑在 `fastlane/Fastfile` 的 `ci_build` lane；workflow 在 `.github/workflows/build-ios.yml`。
