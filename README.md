# 卡密后台 iOS 壳（Capacitor + GitHub Actions 云构建）

把 `https://shawnhfish.com/admin` 包成一个 iOS App，**不需要 Mac**，用 GitHub 的 macOS 机器编译，产出**未签名 IPA**，再用 Sideloadly 自签安装到 iPhone。

> 未签名 IPA 不能直接装。iOS 必须签名，本方案用你自己的 Apple ID 在本地签（免费账号 7 天，付费开发者 1 年）。

---

## 一、上传到 GitHub

1. 注册/登录 GitHub，新建一个**私有**仓库（名字随意，比如 `shawn-admin-ios`）
2. 把本目录里的**全部文件**传上去，**注意 `.github` 这个隐藏目录也要传**（workflow 在里面）
   - 网页上传：Add file → Upload files，把文件夹拖进去
   - 或者用 git：
     ```bash
     git init
     git add -A
     git commit -m "init"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/shawn-admin-ios.git
     git push -u origin main
     ```

## 二、跑云构建

1. 打开仓库 → **Actions** 标签
2. 左侧选 **Build iOS IPA** → 右侧 **Run workflow** → 绿色按钮
3. 等 **10~15 分钟**（第一次要装 CocoaPods 依赖，慢）
4. 构建成功后，点进这次运行 → 页面底部 **Artifacts** → 下载 `App-unsigned-ipa.zip`
5. 解压得到 **`App-unsigned.ipa`**

## 三、装到 iPhone（Sideloadly 自签）

### 准备
- Windows 电脑装 [Sideloadly](https://sideloadly.io/)
- 装 **iTunes**（微软商店版即可，Sideloadly 需要它的驱动）
- iPhone 用数据线连电脑，手机上点「信任此电脑」

### 签名安装
1. 打开 Sideloadly，把 `App-unsigned.ipa` 拖进去（或点 IPA 图标选择）
2. **Apple ID** 填你的 Apple ID（免费账号就行）
3. 点 **Start**
4. 弹出登录框，输入 Apple ID 密码 + **双重认证验证码**
5. 等进度条走完，提示 `Done`
6. iPhone 上：**设置 → 通用 → VPN与设备管理 → 开发者 App → 信任**
7. 桌面出现「卡密后台」图标，点开即用

### 免费账号的限制（重要）
| 限制 | 说明 |
|---|---|
| **7 天有效期** | 免费 Apple ID 签的 App，7 天后打不开，要重新用 Sideloadly 签一次 |
| 最多 3 个 App | 同一 Apple ID 同时最多 3 个自签 App |
| 需要重签 | 想省事就装 **AltStore**，它能在同一 Wi-Fi 下自动 7 天续签 |

想彻底摆脱 7 天：买 **Apple Developer Program（$99/年）**，签出来的有效期 1 年，且能装到任意设备（需注册 UDID）。把 Sideloadly 里的 Apple ID 换成付费账号即可。

---

## 四、这个壳做了什么

- `capacitor.config.json` 的 `server.url` 直接加载 `https://shawnhfish.com/admin`
- `www/index.html` 只是兜底跳转页
- App 名：**卡密后台**；Bundle ID：`com.shawnhfish.admin`
- 图标：`assets/icon.png`（1024×1024），启动图 `assets/splash.png`
- 没有原生功能，就是个全屏 WKWebView

## 五、常见问题

**Q：Actions 里报 `pod install` 失败？**
重跑一次即可，多半是 CocoaPods 源网络抖动。

**Q：构建成功但装不上，报 `Unable to install`？**
IPA 是未签名的，必须先过 Sideloadly 签名。直接拖进爱思助手/Apple Configurator 装不了。

**Q：打开后白屏？**
检查 `capacitor.config.json` 里的 `server.url` 是否是 `https://`，且证书有效。也确认后台没封 UA。

**Q：想改 App 名/图标？**
- 名字：改 `capacitor.config.json` 的 `appName`
- 图标：替换 `assets/icon.png`（1024×1024，不能有透明通道）
- 改完重新跑 workflow

**Q：能不能上架 App Store？**
不建议。这类 WebView 壳 + 授权后台会被拒（Guideline 4.2 最低功能要求）。自己用/小范围分发就走自签。

---

## 六、更省事的替代方案

如果只是自己用，**PWA 更快**：iPhone Safari 打开后台 → 分享 → 添加到主屏幕，全屏无地址栏，不用签名、不过期。

只有在「需要分发给别人安装 IPA」或「要独立 App 图标/启动页」时，才值得走这套云构建。
