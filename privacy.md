# Privacy Policy / 隐私政策

**TimeSpan Converter** — Chrome Extension

*Last updated / 最后更新：2026-05-06*

---

## 中文

### 一、我们不收集任何数据

本扩展（TimeSpan Converter）**不会收集、传输、存储、出售、出租或交换任何用户数据**。包括但不限于：

- 浏览历史、URL、Cookie、Session
- 钱包地址、链上交易内容、余额
- 账号、密码、个人身份信息
- 设备指纹、IP 地址、地理位置
- 网页文本、表单输入、剪贴板内容

### 二、本地配置存储

本扩展通过 Chrome 提供的 [`chrome.storage.sync`](https://developer.chrome.com/docs/extensions/reference/api/storage) API 在本地保存用户在选项页里设置的偏好：

| 字段 | 含义 |
|---|---|
| `enabled` | 功能总开关 |
| `domains` | 域名 / URL 前缀白名单 |
| `timezone` | 显示时区（UTC 或 UTC+8） |
| `precision` | 时间戳识别精度（秒 / 毫秒 / 自动） |
| `color` | 注解文字颜色（hex） |

这些偏好仅保存在用户已登录的 Google 账号下，由 Chrome 自动在用户的设备之间同步。**开发者无法读取这些数据。**

### 三、第三方依赖

本扩展**不引入任何第三方 SDK、不嵌入广告、不发起任何远程请求、不动态加载远程脚本**。所有 JavaScript / CSS / 图标资源均与扩展打包在一起，离线可用。

### 四、权限说明

| 权限 | 用途 | 是否会读取 / 上传数据 |
|---|---|---|
| `storage` | 持久化保存上述用户偏好 | 否 |
| `<all_urls>` (host_permissions) | content script 需要在用户访问任何页面时被加载，再由扩展内部白名单逻辑判断是否真正介入。**非白名单域名上 content script 立即返回，不做任何 DOM 修改。** | 否 |

### 五、变更通知

本隐私政策的任何重大修改将通过更新本页面、提升扩展版本号的方式公示。

### 六、联系方式

如对本政策有疑问、或希望就扩展行为进行核实，请联系：

- Email: `<请填你的联系邮箱>`
- GitHub Issues: `<如已开源，填仓库 issue 链接>`

---

## English

### 1. No Data Collection

The TimeSpan Converter extension does **not collect, transmit, store, sell, rent, or exchange any user data**, including but not limited to:

- Browsing history, URLs, cookies, sessions
- Wallet addresses, on-chain transaction details, balances
- Account credentials, passwords, personal information
- Device fingerprints, IP addresses, geolocation
- Web page content, form inputs, clipboard data

### 2. Local Preferences Storage

The extension uses Chrome's [`chrome.storage.sync`](https://developer.chrome.com/docs/extensions/reference/api/storage) API to persist user preferences set in the options page:

| Field | Purpose |
|---|---|
| `enabled` | Master enable / disable toggle |
| `domains` | Domain / URL-prefix whitelist |
| `timezone` | Display timezone (UTC or UTC+8) |
| `precision` | Timestamp detection precision (seconds / milliseconds / auto) |
| `color` | Annotation text color (hex) |

These preferences are stored only under the user's signed-in Google account and synced between the user's own devices by Chrome. **The developer has no access to this data.**

### 3. Third-Party Dependencies

The extension includes **no third-party SDKs, no advertisements, no remote requests, and no dynamically loaded remote scripts**. All JavaScript, CSS, and icons are bundled with the extension and work offline.

### 4. Permissions

| Permission | Purpose | Reads / Uploads Data? |
|---|---|---|
| `storage` | Persist user preferences listed above. | No |
| `<all_urls>` (host_permissions) | The content script must be available on any page the user visits so the in-extension whitelist logic can decide whether to act. **On non-whitelisted hosts the content script returns immediately without any DOM modification.** | No |

### 5. Changes

Any material change to this policy will be communicated by updating this page and bumping the extension version.

### 6. Contact

For any question regarding this policy or to verify the extension's behavior:

- Email: `<your contact email>`
- GitHub Issues: `<repo issue URL if open-sourced>`
