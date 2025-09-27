# 🔧 API 配置说明

## ⚠️ 重要提示

**百度统计和百度联盟需要先部署网站并获取域名后才能申请！**

1. **第一步**：先将网站部署到 EdgeOne Pages
2. **第二步**：获取 EdgeOne 提供的免费域名
3. **第三步**：使用域名申请百度统计和百度联盟
4. **第四步**：配置 API 密钥

## 📍 配置位置

在 `index.html` 文件的 JavaScript 代码中，找到 `API_CONFIG` 对象（大约在第 524 行）：

```javascript
const API_CONFIG = {
  // 通义千问API配置（已配置）
  TONGYI_API_KEY: "sk-b4018b06f12b41d8b773475455b320cc",
  TONGYI_BASE_URL:
    "https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation",

  // 图片生成API配置
  CRAIYON_API_URL: "https://api.craiyon.com/v3",

  // 百度统计API配置（推荐）
  BAIDU_ANALYTICS_ID: "your_baidu_analytics_id",

  // 百度联盟广告配置（推荐）
  BAIDU_UNION_PID: "your_baidu_union_pid",

  // Google配置（保留）
  GOOGLE_ANALYTICS_ID: "G-XXXXXXXXXX",
  ADSENSE_CLIENT_ID: "ca-pub-XXXXXXXXXX",

  // 网站配置
  BASE_URL: "https://your-domain.com",
  SITE_NAME: "灵感引擎",
};
```

## 🔑 需要配置的 API

### 1. 通义千问 API（已配置 ✅）

**用途：** 生成治愈系文字内容

**当前配置：**

```javascript
TONGYI_API_KEY: "sk-b4018b06f12b41d8b773475455b320cc"; // ✅ 已配置
```

**申请步骤：**

1. 访问 [阿里云 DashScope](https://dashscope.aliyuncs.com/)
2. 注册账号并实名认证
3. 开通通义千问服务
4. 获取 API Key

### 2. Craiyon 图片 API（可选）

**用途：** 生成配图（当前使用 Unsplash 免费图片）

**配置方法：**

```javascript
CRAIYON_API_URL: "https://api.craiyon.com/v3"; // 当前为免费API
```

### 3. 百度统计（推荐 🌟）

**用途：** 网站访问统计和分析

**申请步骤：**

1. 访问 [百度统计](https://tongji.baidu.com/)
2. 注册百度账号并实名认证
3. 添加网站并获取统计代码
4. 获取统计 ID

**配置方法：**

```javascript
BAIDU_ANALYTICS_ID: "xxxxxxxxxxxxxxxx"; // 替换为你的百度统计ID
```

**优势：**

- ✅ 国内访问速度快
- ✅ 中文界面，操作简单
- ✅ 详细的用户行为分析
- ✅ 免费使用

### 4. 百度联盟（推荐 🌟）

**用途：** 广告变现，国内主要广告平台

**申请步骤：**

1. 访问 [百度联盟](https://union.baidu.com/)
2. 注册并实名认证
3. 添加网站并提交审核
4. 审核通过后获取推广位 ID

**配置方法：**

```javascript
BAIDU_UNION_PID: "xxxxxxxxxxxxxxxx"; // 替换为你的百度联盟PID
```

**优势：**

- ✅ 国内用户覆盖率高
- ✅ 广告匹配度高
- ✅ 收益分成合理
- ✅ 支持多种广告形式

### 5. Google Analytics（保留）

**用途：** 网站访问统计（国际用户）

**配置方法：**

```javascript
GOOGLE_ANALYTICS_ID: "G-XXXXXXXXXX"; // 可选配置
```

### 6. Google AdSense（保留）

**用途：** 广告变现（国际用户）

**配置方法：**

```javascript
ADSENSE_CLIENT_ID: "ca-pub-XXXXXXXXXX"; // 可选配置
```

### 7. 网站基础配置

**BASE_URL：** 你的网站域名
**SITE_NAME：** 网站名称

```javascript
BASE_URL: 'https://your-domain.com',  // 替换为你的域名
SITE_NAME: '灵感引擎'  // 可以修改为你的网站名称
```

## 🚀 完整版本 API 配置

如果要使用完整的 Python 版本，还需要配置以下文件：

### 1. `.env` 文件配置

```bash
# 必需配置
TONGYI_API_KEY=your_tongyi_api_key_here
BASE_URL=https://your-domain.com

# 可选配置
TENCENT_SECRET_ID=your_tencent_secret_id
TENCENT_SECRET_KEY=your_tencent_secret_key
GA_MEASUREMENT_ID=G-XXXXXXXXXX
ADSENSE_CLIENT=ca-pub-XXXXXXXXXX
```

### 2. EdgeOne Pages 环境变量

在腾讯云 EdgeOne Pages 项目设置中添加：

| 环境变量名称         | 描述                | 示例值                                |
| -------------------- | ------------------- | ------------------------------------- |
| `TONGYI_API_KEY`     | 通义千问 API 密钥   | `sk-b4018b06f12b41d8b773475455b320cc` |
| `BAIDU_ANALYTICS_ID` | 百度统计 ID         | `xxxxxxxxxxxxxxxx`                    |
| `BAIDU_UNION_PID`    | 百度联盟 PID        | `xxxxxxxxxxxxxxxx`                    |
| `BASE_URL`           | 网站域名            | `https://your-domain.com`             |
| `GA_MEASUREMENT_ID`  | Google Analytics ID | `G-XXXXXXXXXX`                        |

## 💡 配置建议

### 配置步骤：

1. **✅ 已完成：** 通义千问 API 密钥（用于生成内容）
2. **🚀 立即部署：** 上传到 EdgeOne Pages 获取免费域名
3. **🌟 域名获取后：** 申请百度统计（用于数据分析）
4. **🌟 域名获取后：** 申请百度联盟（用于变现）
5. **可选：** Google Analytics（国际用户统计）
6. **可选：** Google AdSense（国际用户变现）

### 安全提示：

- ⚠️ 不要将 API 密钥提交到公开的 Git 仓库
- ✅ 使用环境变量存储敏感信息
- ✅ 定期轮换 API 密钥
- ✅ 监控 API 使用量

## 🔍 验证配置

配置完成后，可以通过以下方式验证：

1. **打开浏览器开发者工具（F12）**
2. **查看 Console 控制台**
3. **应该看到：**

   ```
   ✨ 灵感引擎已启动
   🔧 API配置位置：在 JavaScript 代码中的 API_CONFIG 对象
   📝 要配置真实API，请修改 API_CONFIG 对象中的值
   ```

4. **如果配置了真实 API，会显示相应的成功信息**

## 📞 技术支持

如果在配置过程中遇到问题：

1. 检查 API 密钥格式是否正确
2. 确认 API 服务是否正常
3. 查看浏览器控制台错误信息
4. 参考各 API 官方文档

---

**🎉 配置完成后，你的灵感引擎就可以自动生成内容了！**
