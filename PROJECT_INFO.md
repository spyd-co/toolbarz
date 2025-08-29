# ToolbarZ 项目信息

## 仓库信息
- **项目名称**: ToolbarZ
- **版本**: v2.0.0
- **创建时间**: 2025年8月29日
- **技术栈**: Vue 3 + Vite + JavaScript

## 特性
- ✅ 扁平化设计风格
- ✅ 降低饱和度的色彩方案
- ✅ 支持多种按钮变体（default, primary, secondary, danger）
- ✅ 支持文字位置控制（右侧/下方）
- ✅ 自定义工具栏背景色
- ✅ 响应式设计
- ✅ 零间距布局

## 开发命令
```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建项目
npm run build
```

## Git 操作
```bash
# 查看状态
git status

# 查看历史
git log --oneline --graph

# 查看标签
git tag
```

## 项目结构
```
src/
├── component/
│   └── common/
│       └── ToolbarZ.vue    # 主要组件
├── App.vue                 # 示例应用
├── main.js                 # 入口文件
├── style.css              # 全局样式
└── icons.js               # 图标定义
```

## 颜色方案 (降低饱和度)
- **Primary**: #809fbf (原 #007bff)
- **Secondary**: #8a9199 (原 #6c757d) 
- **Danger**: #c8858f (原 #dc3545)
- **Default**: 透明背景
