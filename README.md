# 隐私政策中心

这个仓库包含了所有项目的隐私政策文档。使用 GitHub Pages 托管，提供清晰的隐私政策展示界面。

## 项目列表

- [Coze Cut](projects/coze-cut/) - Chrome扩展的隐私政策
- [项目2](projects/project-2/) - 待添加
- [项目3](projects/project-3/) - 待添加

## 目录结构

```
privacy-policies/
├── README.md
├── assets/           # 静态资源
│   ├── css/         # 样式文件
│   ├── js/          # JavaScript文件
│   └── images/      # 图片资源
├── index.html       # 主页
└── projects/        # 各项目隐私政策
    └── coze-cut/   # Coze Cut 项目
```

## 如何添加新项目

1. 在 `projects` 目录下创建新项目文件夹
2. 复制 `projects/coze-cut/index.html` 作为模板
3. 修改内容以适应新项目
4. 在主页 `index.html` 中添加项目卡片
5. 更新 README.md 的项目列表

## 本地开发

1. 克隆仓库
```bash
git clone [仓库地址]
cd privacy-policies
```

2. 使用本地服务器预览
```bash
# 使用 Python 的简单 HTTP 服务器
python -m http.server 8000
```

3. 访问 `http://localhost:8000` 预览

## 部署

项目使用 GitHub Pages 部署：

1. 推送更改到 main 分支
2. GitHub Actions 会自动部署到 Pages
3. 访问 `https://[用户名].github.io/privacy-policies/`

## 贡献指南

1. Fork 仓库
2. 创建特性分支
3. 提交更改
4. 发起 Pull Request

## 许可证

MIT License 