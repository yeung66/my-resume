# My Resume

一个简洁的在线简历生成器，支持导入 JSON 数据并导出为 PDF。

## 特性

- **A4 格式** - 紧凑布局，适合打印和 PDF 导出
- **深色主题** - 现代科技感设计
- **JSON 驱动** - 内容与样式分离，易于维护
- **客户端渲染** - 无需后端，纯静态部署
- **隐私友好** - 数据保存在本地，不上传服务器

## 使用方法

### 在线使用

1. 访问 [在线演示](https://yeung66.github.io/my-resume)
2. 点击「下载模板」获取 JSON 模板
3. 编辑模板填入你的信息
4. 点击「导入 JSON」上传你的简历数据
5. 点击「导出 PDF」保存为 PDF 文件

### 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## JSON 格式

```json
{
  "basics": {
    "name": "姓名",
    "title": "职位",
    "email": "email@example.com",
    "location": "城市",
    "summary": "自我介绍",
    "profiles": [
      { "network": "GitHub", "url": "https://github.com/username" }
    ]
  },
  "skills": {
    "languages": ["Java", "Python"],
    "frameworks": ["Spring Boot"],
    "tools": ["Docker"],
    "databases": ["MySQL"]
  },
  "experience": [...],
  "projects": [...],
  "education": [...],
  "certifications": [...],
  "languages": [...]
}
```

完整模板可通过页面上的「下载模板」按钮获取。

## 部署

### GitHub Pages

1. Fork 此仓库
2. 进入 Settings > Pages
3. Source 选择 GitHub Actions
4. 推送代码后自动部署

### Cloudflare Pages

1. 连接 GitHub 仓库
2. 构建命令：`npm run build`
3. 输出目录：`dist`

## 技术栈

- [Astro](https://astro.build/) - 静态站点生成
- Vanilla JavaScript - 客户端渲染
- CSS - A4 打印优化

## License

MIT
