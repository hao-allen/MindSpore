# 🌟 灵感引擎 - EdgeOne Pages 部署版

一个基于 AI 的自动化内容生成和广告变现网页项目，使用 EdgeOne Pages 实现零配置自动部署。

## 🎯 项目特色

- ✨ **零成本启动** - 使用免费 API 和 EdgeOne Pages
- 🤖 **全自动化** - EdgeOne Pages 自动构建和部署
- 💰 **广告变现** - 集成 Google AdSense 等广告平台
- 📱 **响应式设计** - 完美适配手机和电脑
- 🔍 **SEO 优化** - 自动生成 sitemap 和 meta 标签

## 📊 预期收益

| 时间周期 | 月 PV   | 月收入 | 投入成本 |
| -------- | ------- | ------ | -------- |
| 3 个月   | 30,000  | ¥500+  | ¥0       |
| 6 个月   | 100,000 | ¥1500+ | ¥0       |
| 12 个月  | 300,000 | ¥3000+ | ¥0       |

## 🚀 快速开始

### 1. 环境准备

确保你已经拥有：

- GitHub 账号
- 腾讯云账号（用于 EdgeOne Pages）
- 阿里云账号（用于通义千问 API）

### 2. 克隆项目

```bash
git clone <your-repo-url>
cd inspiration-engine
```

### 3. 配置环境变量

创建 `.env` 文件：

```bash
# 必需配置
TONGYI_API_KEY=your_api_key_here        # 通义千问API密钥
BASE_URL=https://your-domain.com        # 你的网站域名

# 可选配置
GA_MEASUREMENT_ID=G-XXXXXXXXXX          # Google Analytics ID
ADSENSE_CLIENT=ca-pub-XXXXXXXXXX        # Google AdSense客户端ID
```

### 4. 测试运行

```bash
python src/main.py
```

## 🌐 EdgeOne Pages 部署

### 第一步：开通 EdgeOne Pages

1. 登录 [腾讯云控制台](https://console.cloud.tencent.com/)
2. 进入 EdgeOne → Pages 服务
3. 开通 Pages 服务（免费版）

### 第二步：创建项目

1. 点击"新建项目"
2. 选择"从 GitHub 导入"
3. 授权并选择你的仓库
4. 配置构建设置：
   - **构建命令**：`python src/main.py`
   - **输出目录**：`./`
   - **根目录**：`/`
   - **Python 版本**：3.9

### 第三步：配置环境变量

在项目设置中添加环境变量：

| 环境变量名称        | 描述                | 示例值                    |
| ------------------- | ------------------- | ------------------------- |
| `TONGYI_API_KEY`    | 通义千问 API 密钥   | `sk-xxxxxxxxxxxxxxxx`     |
| `BASE_URL`          | 你的网站域名        | `https://your-domain.com` |
| `GA_MEASUREMENT_ID` | Google Analytics ID | `G-XXXXXXXXXX`            |

### 第四步：自动部署

1. 推送代码到 GitHub 仓库
2. EdgeOne Pages 自动检测并开始构建
3. 构建完成后自动部署到全球 CDN

## ⏰ 定时更新

如果需要定时更新内容，可以使用 GitHub Actions：

```yaml
# .github/workflows/schedule.yml
on:
  schedule:
    - cron: "0 18 * * *" # 每天UTC 18点（北京时间凌晨2点）
```

## 📈 运营指南

### 内容策略

**每日内容构成（10 条）：**

- 🌸 治愈系短句（3 条）
- 🧠 冷知识科普（2 条）
- 💪 励志名言（2 条）
- 🖼️ 趣味图片（2 条）
- 👤 用户投稿（1 条）

### 推广渠道

1. **社交媒体**

   - 小红书：发布内容截图引流
   - 微博：创建话题#今日治愈瞬间
   - 豆瓣：在相关小组分享
   - 知乎：回答相关问题植入链接

2. **SEO 优化**
   - 关键词：治愈、励志、正能量、每日灵感
   - 定期发布长文内容
   - 与其他正能量网站交换友链

### 变现策略

#### 广告变现

- **Google AdSense**：主要收入来源
- **国内联盟**：百度网盟、阿里汇川
- **广告位**：顶部 banner、内容间原生广告

#### 进阶变现

- **会员服务**：去广告会员 ¥9.9/月
- **数字商品**：壁纸合集、灵感日历
- **品牌合作**：软文植入、定制内容

## 🛠️ 技术架构

```
[GitHub仓库] → [EdgeOne Pages] → [自动构建] → [内容生成] → [全球CDN部署]
     ↓
[定时更新] → [推送代码] → [触发构建] → [更新内容] → [自动部署]
```

### 技术栈

- **前端**：HTML + CSS + JavaScript
- **后端**：Python 3.9+
- **AI 服务**：通义千问 API + Craiyon API
- **部署**：EdgeOne Pages
- **统计**：Google Analytics + AdSense

## 🔍 故障排除

### 常见问题

#### 1. 构建失败

- 检查环境变量配置
- 查看构建日志
- 验证 API 密钥有效性

#### 2. 内容生成失败

- 检查通义千问 API 密钥
- 验证网络连接
- 查看构建日志

#### 3. 部署失败

- 检查输出目录配置
- 验证文件生成
- 查看部署日志

## 📞 技术支持

- 📧 Email: your-email@example.com
- 🐦 Twitter: @your-twitter
- 📱 微信: your-wechat

---

**⭐ 如果这个项目对你有帮助，请给个 Star 支持一下！**
