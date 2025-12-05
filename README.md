# 个人简历网站

一个简约现代风格的个人简历网站，使用纯HTML/CSS/JavaScript构建，易于定制和部署。

## 功能特点

- 简约现代的设计风格
- 完全响应式布局（支持桌面/平板/手机）
- 流畅的动画效果和交互
- 4大核心模块：个人介绍、技能清单、工作经历、项目展示
- 打字机效果、平滑滚动、滚动动画
- 免费部署到GitHub Pages
- 无需构建工具，开箱即用

## 项目结构

```
resume-website/
├── index.html              # 主页面
├── css/
│   ├── style.css          # 主样式文件
│   └── responsive.css     # 响应式设计
├── js/
│   └── main.js            # 交互逻辑
├── images/
│   ├── avatar.jpg         # 个人头像（需要添加）
│   └── projects/          # 项目截图（需要添加）
├── assets/
│   └── resume.pdf         # 可下载的PDF简历（需要添加）
└── README.md              # 本文件
```

## 快速开始

### 1. 本地预览

在项目目录下启动一个简单的HTTP服务器：

```bash
# 方式1：使用Python 3
cd ~/resume-website
python -m http.server 8000

# 方式2：使用Python 2
python -m SimpleHTTPServer 8000
```

然后在浏览器中打开 `http://localhost:8000`

### 2. 自定义内容

网站的所有内容都使用占位符，你需要替换为自己的真实信息。所有需要修改的地方都有 `<!-- TODO: ... -->` 注释标记。

## 内容填写指南

### 📝 基本信息（在 index.html 中搜索 "TODO"）

1. **页面标题和Meta信息**（第6-9行）
   - 替换 `<title>` 和 meta 标签中的内容
   - 修改 `name="author"` 为你的名字

2. **导航栏品牌名**（第32行）
   - 替换 "Your Name" 为你的名字或Logo文本

3. **Hero Section - 个人介绍**（第49-80行）
   - 姓名：替换 "张三"
   - 职位：修改打字机效果的文本（也需要在 js/main.js 第70行修改）
   - 个人简介：替换为你的介绍
   - 社交媒体链接：替换 GitHub、LinkedIn、Email、Twitter 等链接
   - 头像图片：替换 `images/avatar.jpg`（或使用占位符）

4. **About Section - 关于我**（第95-127行）
   - 详细介绍：替换为你的详细个人介绍
   - 个人信息：修改姓名、位置、经验年限、学历等

5. **Skills Section - 技能清单**（第133-206行）
   - 根据你的实际技能修改前端、后端、工具、软技能
   - 可以添加或删除技能标签
   - 图标使用 Font Awesome，参考：https://fontawesome.com/icons

6. **Experience Section - 工作经历**（第212-290行）
   - 替换为你的真实工作经历
   - 修改公司名称、职位、时间、工作内容
   - 可以添加或删除经历条目
   - 修改技术标签

7. **Projects Section - 项目展示**（第296-405行）
   - 替换为你的实际项目
   - 修改项目名称、描述、技术栈
   - 添加项目截图到 `images/projects/`
   - 更新 GitHub 和 Demo 链接

8. **Contact Section - 联系方式**（第411-463行）
   - 替换邮箱、电话、位置、微信等联系方式

9. **Footer - 页脚**（第467-478行）
   - 修改版权信息中的名字和年份

### 🎨 样式定制（在 css/style.css 中）

如果你想修改配色方案，在 `css/style.css` 第12-20行修改 CSS 变量：

```css
:root {
    --primary-color: #2C3E50;      /* 主色调 */
    --secondary-color: #3498DB;    /* 辅助色 */
    --accent-color: #E74C3C;       /* 强调色 */
    /* ... */
}
```

### ⚙️ 功能定制（在 js/main.js 中）

1. **打字机效果文本**（第70行）
   ```javascript
   const texts = [
       '你的职位1',
       '你的职位2',
       '你的职位3',
       '你的职位4'
   ];
   ```

2. **可选功能**（在 js/main.js 底部）
   - 返回顶部按钮：取消注释第259行 `initBackToTop();`
   - 深色模式切换：取消注释第347行 `initDarkModeToggle();`

### 📸 添加图片

1. **个人头像**
   - 将你的头像保存为 `images/avatar.jpg`
   - 推荐尺寸：350x350像素，正方形
   - 格式：JPG 或 PNG，大小不超过200KB

2. **项目截图**
   - 将项目截图保存到 `images/projects/` 目录
   - 命名为：`project1.jpg`, `project2.jpg` 等
   - 推荐尺寸：400x250像素或比例相近
   - 格式：JPG 或 PNG

3. **PDF简历**（可选）
   - 将你的PDF简历保存为 `assets/resume.pdf`
   - 这样用户可以点击下载按钮下载你的简历

## 部署到GitHub Pages

### 步骤1：创建GitHub仓库

1. 登录 GitHub
2. 创建新仓库
   - 仓库名：`your-username.github.io` 或任意名称（如 `resume`）
   - 设置为公开（Public）

### 步骤2：推送代码

```bash
# 在项目目录下
cd ~/resume-website

# 初始化Git仓库
git init

# 添加所有文件
git add .

# 创建提交
git commit -m "Initial commit: Personal resume website"

# 添加远程仓库（替换为你的GitHub用户名和仓库名）
git remote add origin https://github.com/your-username/your-repo-name.git

# 推送代码
git branch -M main
git push -u origin main
```

### 步骤3：启用GitHub Pages

1. 进入你的GitHub仓库页面
2. 点击 **Settings**（设置）
3. 在左侧菜单找到 **Pages**
4. 在 **Source** 下选择：
   - Branch: `main`
   - Folder: `/ (root)`
5. 点击 **Save**
6. 等待几分钟，你的网站将在以下地址可访问：
   - `https://your-username.github.io/repo-name/`
   - 如果仓库名是 `your-username.github.io`，则是 `https://your-username.github.io/`

### 更新网站

当你修改内容后，使用以下命令更新：

```bash
git add .
git commit -m "Update content"
git push
```

GitHub Pages 会自动重新部署你的网站。

## 其他部署选项

### Netlify

1. 访问 [netlify.com](https://www.netlify.com/)
2. 拖拽项目文件夹到页面
3. 自动部署完成

### Vercel

1. 访问 [vercel.com](https://vercel.com/)
2. 连接GitHub仓库
3. 自动部署

### Cloudflare Pages

1. 访问 [pages.cloudflare.com](https://pages.cloudflare.com/)
2. 连接GitHub仓库
3. 配置构建设置（无需构建命令）
4. 部署

## 浏览器支持

- Chrome（推荐）
- Firefox
- Safari
- Edge
- 移动端浏览器

## 技术栈

- HTML5
- CSS3（Flexbox、Grid、变量、动画）
- Vanilla JavaScript（ES6+）
- Font Awesome 图标
- Google Fonts

## 优化建议

1. **图片优化**
   - 使用 [TinyPNG](https://tinypng.com/) 压缩图片
   - 使用 WebP 格式可以进一步减小文件大小

2. **SEO优化**
   - 修改 meta 标签
   - 添加 sitemap.xml
   - 使用语义化HTML标签

3. **性能优化**
   - 已启用滚动动画优化
   - 考虑启用图片懒加载（js/main.js 中有代码）

4. **自定义域名**
   - 在GitHub Pages设置中可以配置自定义域名
   - 需要在你的域名提供商处配置DNS

## 常见问题

### 1. 图片不显示？
- 检查图片路径是否正确
- 确保图片文件名和HTML中的引用一致（注意大小写）
- 占位符会自动加载，显示 "Your Photo" 或 "Project X"

### 2. 打字机效果不工作？
- 检查浏览器控制台是否有错误
- 确认 js/main.js 已正确加载
- 检查 `id="typing-text"` 元素是否存在

### 3. 移动端菜单无法打开？
- 确认 js/main.js 已加载
- 检查是否有JavaScript错误
- 尝试清除浏览器缓存

### 4. GitHub Pages 404错误？
- 确认仓库设置中已启用Pages
- 检查文件名是否为 `index.html`
- 等待几分钟让部署完成

## 许可证

本项目使用 MIT 许可证，你可以自由使用、修改和分发。

## 支持

如果你在使用过程中遇到问题，可以：
1. 检查浏览器控制台的错误信息
2. 确认所有文件路径正确
3. 参考本README的内容填写指南

## 更新日志

- **v1.0.0** (2024) - 初始版本
  - 完整的响应式设计
  - 4大核心模块
  - 平滑滚动和动画效果
  - GitHub Pages部署支持

---

**开始定制你的个人简历网站吧！** 🚀

记得将所有 TODO 标记的内容替换为你自己的信息！
