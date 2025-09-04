# 🌐 多语言翻译工具

一个基于火山方舟API的现代化多语言翻译Web应用，支持多种翻译模式和语言组合。

**版本：v1.1.0**

## ✨ 功能特性

- **🔄 多语言支持** - 支持中文、英文、日文、韩文、法文、德文、西班牙文、俄文、意大利文、葡萄牙文
- **🎯 多种翻译模式** - 支持逐句翻译、整段翻译、专业翻译三种模式
- **🎨 自定义背景** - 可设置翻译结果的背景文字（如"翻译"、"Translation"等）
- **📱 响应式设计** - 完美适配桌面端和移动端
- **⚡ 快速响应** - 基于高性能API的即时翻译
- **💾 结果保存** - 支持下载翻译结果为文本文件

## 🚀 快速开始

### 环境要求
- Python 3.7+
- 火山方舟API Key

### 安装步骤

1. **克隆项目**
   ```bash
   git clone https://github.com/ryohgicc/muti_language_translation.git
   cd muti_language_translation
   ```

2. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```

3. **配置API Key**
   - 在网页界面中点击设置按钮输入您的火山方舟API Key
   - API Key将自动保存在浏览器cookie中（有效期30天）
   - 无需手动配置文件，刷新页面后自动加载

4. **启动应用**
   ```bash
   # 使用Python启动本地服务器
   python -m http.server 8000
   
   # 或直接打开index.html文件
   open index.html
   ```

### 在线使用
直接访问：[项目GitHub Pages](https://ryohgicc.github.io/muti_language_translation)

## 📖 使用指南

### 基本翻译流程
1. **输入API Key** - 在顶部输入框填入火山方舟API密钥
2. **选择翻译模式** - 选择逐句翻译、整段翻译或专业翻译
3. **设置语言** - 选择源语言和目标语言
4. **输入文本** - 在左侧文本框输入需要翻译的内容
5. **获取结果** - 点击"翻译"按钮获取翻译结果
6. **保存结果** - 点击"下载"按钮保存翻译结果到本地

### 翻译模式说明
- **逐句翻译** - 按句子为单位进行翻译，适合短文
- **整段翻译** - 按段落为单位进行翻译，保持上下文连贯
- **专业翻译** - 使用专业术语进行翻译，适合技术文档

### 自定义背景
在"翻译背景"输入框中输入您想要的背景文字，翻译结果区域将显示该文字作为水印背景。

## 🛠️ 技术栈

- **前端**: HTML5, CSS3, JavaScript (ES6+)
- **API**: 火山方舟翻译API
- **部署**: GitHub Pages
- **版本控制**: Git

## 📁 项目结构

```
muti_language_translation/
├── index.html          # 主页面文件
├── README.md           # 项目说明文档
├── requirements.txt    # Python依赖列表
├── templates/          # 模板文件目录
│   └── index.html     # 备用模板文件
└── .gitignore         # Git忽略文件
```

## 🔧 配置说明

### API配置
项目使用火山方舟翻译API，您需要：
1. 注册火山引擎账号
2. 开通翻译服务
3. 获取API Key并填入应用

### 自定义配置
可以通过修改`index.html`文件中的以下部分来自定义：
- 支持的语言列表
- 默认翻译模式
- 界面样式主题

## 🤝 贡献指南

欢迎提交Issue和Pull Request来改进这个项目！

### 开发步骤
1. Fork本项目
2. 创建您的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个Pull Request

## 📄 许可证

本项目采用MIT许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙋‍♂️ 支持与联系

- **Issues**: [提交问题](https://github.com/ryohgicc/muti_language_translation/issues)
- **邮箱**: 如有问题请联系项目维护者

## 🔄 更新日志

### v1.0.0 (2024-01-XX)
- ✨ 初始版本发布
- 🎯 支持三种翻译模式
- 🌍 支持10种语言互译
- 📱 响应式设计
- 💾 下载翻译结果功能

---

⭐ 如果这个项目对您有帮助，请给它一个Star！