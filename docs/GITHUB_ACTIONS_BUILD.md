# 用 GitHub Actions 云端编译并签名 IPA

Fork 本仓库后，在 GitHub 上点按钮即可在 macOS 云主机里编译出 IPA，装到手机用 SideStore 续签（免费账号描述文件 7 天过期是苹果限制）。

**先确认你是哪种 Apple 账号：**

| 账号类型 | CI 怎么走 | 你需要准备什么 |
|---|---|---|
| **免费 Apple ID（Personal Team）** | **预导出签名**：把在 Mac 上用 Xcode 生成的 `.p12` + 描述文件放进 Secrets | 下面 **「免费账号：Mac 一次性准备」**（只需做一次） |
| **已加入 Apple Developer Program（$99/年）** | **Portal 自动签名**：fastlane `cert` + `sigh` | `APPLE_ID` + `FASTLANE_SESSION` + `TEAM_ID`（可自动探测） |

> 免费账号在 Developer Portal 网页上看不到 Membership、fastlane 探测到 **0 个 team** 是正常现象——苹果不把 Personal Team 放进 Portal API。不要只靠 `FASTLANE_SESSION` + 自动探测；请走「预导出签名」或加入付费计划。

---

## 免费账号：Mac 一次性准备

只需在**有 Xcode 的 Mac**上做**一次**。之后 GitHub Actions 可反复构建，无需再开 Xcode。

### 1. 用 Xcode 激活 Personal Team

```bash
# 克隆你的 fork（路径按实际情况改）
git clone https://github.com/<你的用户名>/qiongtu.git && cd qiongtu
open XiuTu.xcodeproj
```

在 Xcode 里依次：

1. **Xcode → Settings → Accounts** → 点 **+** → 登录你的 Apple ID（应显示为 **Personal Team** / Free）。
2. 选中工程 **XiuTu** → **Signing & Capabilities** → 勾选 **Automatically manage signing**，Team 选 **Personal Team**。
3. **Bundle Identifier** 改成你在 CI 里要用的值（例如 `com.godgan.qiongtu`），与后面的 `BUNDLE_ID` secret **完全一致**。
4. iPhone 用数据线连 Mac（首次需信任电脑），顶部设备选你的 iPhone，**Product → Run**（▶）跑一遍。  
   若不想真机跑：Accounts 里选中团队 → **Manage Certificates…** → **+** → **Apple Development**，也算激活证书。

跑成功后，本机钥匙串里会有 **Apple Development** 证书，并生成与 Bundle ID 匹配的开发描述文件（约 7 天有效，过期需在本机重跑 Run 或重新导出描述文件）。

### 2. 查 TEAM_ID（10 位字母数字）

**Xcode → Settings → Accounts** → 选中你的 Apple ID → 右侧点 **Personal Team** → 界面里会显示 **Team ID**。  
记下后填到 GitHub Secret `TEAM_ID`（可选：不填也行，CI 会从描述文件里读）。

### 3. 导出 `.p12` 证书

1. 打开 **钥匙串访问**（Keychain Access）→「我的证书」。
2. 展开 **Apple Development: …** → 选中**子项私钥+证书**（或整个 Apple Development 条目）→ 右键 **导出** → 格式选 **个人信息交换 (.p12)**，设一个导出密码（记住，后面当 secret 用）。

### 4. 导出描述文件 `.mobileprovision`

**方式 A（推荐）**：Xcode → **Settings → Accounts** → 选中账号 → **Download Manual Profiles**（若有），然后在终端：

```bash
ls -lt ~/Library/MobileDevice/Provisioning\ Profiles/
# 用文本编辑器打开最新的 .mobileprovision，确认 Name/Bundle 里有你的 BUNDLE_ID
```

**方式 B**：从 Xcode 工程 Signing 面板点 Provisioning Profile 旁的 **i** 查看并定位文件。

### 5. 转成 Base64 放进 GitHub Secrets

在 Mac 终端（把路径换成你的文件）：

```bash
base64 -i ~/Desktop/你的证书.p12 | pbcopy
# → 粘贴为 Secret：SIGNING_CERTIFICATE_BASE64

base64 -i ~/Library/MobileDevice/Provisioning\ Profiles/xxxxxxxx.mobileprovision | pbcopy
# → 粘贴为 Secret：PROVISIONING_PROFILE_BASE64
```

在仓库 **Settings → Secrets and variables → Actions** 添加：

| Secret | 必填 | 说明 |
|---|---|---|
| `SIGNING_CERTIFICATE_BASE64` | 是 | 上一步 p12 的 Base64 **整段** |
| `SIGNING_CERTIFICATE_PASSWORD` | 是 | 导出 p12 时设的密码 |
| `PROVISIONING_PROFILE_BASE64` | 是 | 描述文件 Base64 **整段** |
| `BUNDLE_ID` | 是 | 与 Xcode 里、描述文件里一致 |
| `TEAM_ID` | 可选 | Personal Team 的 10 位 ID |

此路径**不需要** `FASTLANE_SESSION` / `APPLE_ID`（除非你还想保留以便将来升级付费账号）。

### 6. 去 GitHub 跑构建

**Actions → 构建 iOS IPA → Run workflow**。日志里应出现：`使用「预导出签名」模式`。

描述文件快过期时：在 Mac 上再 **Product → Run** 一次，重新导出 `PROVISIONING_PROFILE_BASE64`（证书一般可继续用）。

---

## 费用与安全

**费用：公开仓库零成本。** 公开仓库使用 GitHub Actions 完全免费，macOS runner 也一样。

**安全：** Secrets 加密且不可回读；fork 来的 PR 拿不到 secrets。不要把 p12 密码或 `FASTLANE_SESSION` 写进代码或 issue。

---

## 一、准备仓库（公开即可）

1. **Fork** 本仓库或 push 到你自己的公开仓库。
2. **Fork 后先启用 Actions**：打开仓库 **Actions** 页，点绿色按钮启用 workflow（只需一次）。

---

## 二、配置 Secrets（付费 Portal 路径）

已加入 **Apple Developer Program** 时用这一套（与免费路径二选一或并存；**同时配齐 SIGNING_* 时优先走免费预导出路径**）：

| Secret 名称 | 必填 | 用途 |
|---|---|---|
| `APPLE_ID` | 必填 | Apple ID 邮箱 |
| `FASTLANE_SESSION` | 推荐 | `fastlane spaceauth -u 邮箱` 生成（双重认证必需） |
| `APPLE_ID_PASSWORD` | 可选 | 未开双重认证时的备用 |
| `TEAM_ID` | 可选 | 10 位 Team ID；留空则 Portal 自动探测 |
| `BUNDLE_ID` | 必填¹ | 你自己的 Bundle ID |
| `DEVICE_UDID` | 可选 | 填了会在 Portal 注册设备 |

¹ 也可在 Run workflow 时填 `bundle_id` 输入框。

### 获取 FASTLANE_SESSION

```bash
gem install fastlane
fastlane spaceauth -u 你的AppleID邮箱
```

把输出里 `Pass the following via the FASTLANE_SESSION...` **整段**粘贴为 secret。过期后重新生成。

### 获取 DEVICE_UDID

SideStore 安装流程、访达/iTunes 设备页（点序列号切换）均可查看。

---

## 三、触发构建

**Actions → 构建 iOS IPA → Run workflow**，等待约 15–25 分钟。

---

## 四、下载 IPA

Run 详情页底部 **Artifacts → Qiongtu-IPA**，解压得 `Qiongtu.ipa`。

---

## 五、用 SideStore 安装和自动续签

1. 按 [SideStore 文档](https://docs.sidestore.io/) 用**与签名相同**的 Apple ID 安装 SideStore。
2. 把 IPA 传到手机 → SideStore → **My Apps → +** 安装。
3. 保持 SideStore VPN，定期打开以自动续签（免费账号每 7 天）。

---

## 六、常见问题

**报错「账号下没有任何 team」/ Portal 返回 0 个 team**  
你是免费 Personal Team。请按本文 **「免费账号：Mac 一次性准备」** 配置 `SIGNING_*` secrets，不要依赖 `TEAM_ID` 自动探测。

**预导出路径报错签名失败 / profile doesn't match**  
确认 `BUNDLE_ID` 与描述文件一致；描述文件是否过期（Mac 上重跑 Run 再导出）；`TEAM_ID` 是否与 Personal Team 一致。

**401 / session expired（仅 Portal 路径）**  
重新 `fastlane spaceauth` 更新 `FASTLANE_SESSION`。

**maximum number of certificates（Portal 路径）**  
到开发者后台吊销不用的 Development 证书后重跑。

**AI 功能不能用**  
与签名无关，需自行配置各平台 API Key，见 README。

---

## 技术细节（可以不看）

- 单 target `XiuTu`，scheme 已共享；workflow 只编 iOS 设备切片。
- **预导出路径**：导入 p12 + 描述文件 → `gym` 手动签名导出 IPA（适合免费 Personal Team）。
- **Portal 路径**：`cert` → `register_devices`（可选）→ `sigh` → `gym`（适合付费开发者计划）。
- 实现：`fastlane/Fastfile` 的 `ci_build`；`.github/workflows/build-ios.yml`。