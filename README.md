# ToolbarZ - Vue 工具栏组件 (更新版)

一个功能强大且灵活的 Vue 3 工具栏组件，支持通过 JSON 配置自定义按钮布局，采用现代扁平化设计风格。

## 🎨 新特性 (v0.3)

- ✅ **Ribbon 分组功能** - 类似 Microsoft Office 的 Ribbon 界面
- ✅ **二级分组支持** - 每个分组内可包含多个子分组
- ✅ **灵活布局** - 子分组可设置横向或纵向排列
- ✅ **分组标签** - 在分组下方显示分组名称

## 🎨 特性 (v0.2)

- ✅ **扁平化设计** - 无边框、无阴影的现代风格
- ✅ **零间距布局** - 按钮间距为0，紧密排列
- ✅ **背景色变体** - 支持 default、primary、secondary、danger 四种风格
- ✅ **文字位置控制** - 支持文字在右侧或下方显示
- ✅ **自定义工具栏背景** - 可设置工具栏背景色，默认白色

## 基本特性

- ✅ **Composition API** 和 **JavaScript** 实现
- ✅ 支持**水平**和**垂直**布局
- ✅ **图标**、**文字**、**快捷键**配置
- ✅ 多种**按钮尺寸**（small、medium、large）
- ✅ 支持**分组**显示
- ✅ **无图标**或**无文字**按钮
- ✅ **可选快捷键**
- ✅ **鼠标悬停提示**（显示名称和快捷键）

## 安装

```bash
npm install vue
npm install @vitejs/plugin-vue
```

## 基本用法

### 传统工具栏

```vue
<template>
  <ToolbarZ :config="toolbarConfig" @button-click="handleButtonClick" />
</template>

<script>
import { ref } from 'vue'
import ToolbarZ from './component/common/ToolbarZ.vue'

export default {
  components: { ToolbarZ },
  setup() {
    const toolbarConfig = {
      direction: 'horizontal',        // 布局方向
      backgroundColor: '#ffffff',    // 工具栏背景色
      buttons: [
        {
          id: 'save',
          name: '保存文件',
          text: '保存',
          icon: '💾',
          shortcut: 'Ctrl+S',
          size: 'medium',
          variant: 'primary',         // 背景色变体
          textPosition: 'right'       // 文字位置
        }
      ]
    }
    
    const handleButtonClick = (button) => {
      console.log('按钮被点击:', button)
    }
    
    return { toolbarConfig, handleButtonClick }
  }
}
</script>
```

### Ribbon 工具栏 (新功能)

```vue
<template>
  <ToolbarZ :config="ribbonConfig" @button-click="handleButtonClick" />
</template>

<script>
import { ref } from 'vue'
import ToolbarZ from './component/common/ToolbarZ.vue'

export default {
  components: { ToolbarZ },
  setup() {
    const ribbonConfig = {
      direction: 'horizontal',      // Ribbon仅在水平方向有效
      backgroundColor: '#f8f9fa',
      ribbonGroups: [               // 使用ribbonGroups替代buttons
        {
          name: '文件',             // 分组名称
          subGroups: [              // 二级分组
            {
              direction: 'vertical', // 子分组布局：'horizontal' 或 'vertical'
              buttons: [
                {
                  id: 'new',
                  name: '新建',
                  text: '新建',
                  icon: '📄',
                  variant: 'default',
                  size: 'small'
                },
                {
                  id: 'open',
                  name: '打开',
                  text: '打开',
                  icon: '📂',
                  variant: 'default',
                  size: 'small'
                }
              ]
            },
            {
              direction: 'horizontal',
              buttons: [
                {
                  id: 'save',
                  name: '保存',
                  text: '保存',
                  icon: '💾',
                  variant: 'primary',
                  size: 'large',
                  textPosition: 'bottom'
                }
              ]
            }
          ]
        }
      ]
    }
    
    const handleButtonClick = (button) => {
      console.log('按钮被点击:', button)
    }
    
    return { ribbonConfig, handleButtonClick }
  }
}
</script>
```

## 配置选项

### 工具栏配置 (config)

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| direction | String | 'horizontal' | 布局方向：'horizontal' 或 'vertical' |
| backgroundColor | String | '#ffffff' | 工具栏背景色 |
| buttons | Array | [] | 传统模式：按钮配置数组 |
| ribbonGroups | Array | [] | **Ribbon模式**：分组配置数组 |

### Ribbon分组配置 (ribbonGroup)

| 属性 | 类型 | 必需 | 说明 |
|------|------|------|------|
| name | String | ✅ | 分组名称，显示在分组下方 |
| subGroups | Array | ✅ | 二级分组数组 |

### 二级分组配置 (subGroup)

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| direction | String | 'horizontal' | 子分组布局：'horizontal' 或 'vertical' |
| buttons | Array | [] | 按钮配置数组 |

### 按钮配置 (button)

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| id | String | - | 按钮唯一标识 |
| name | String | - | 悬停提示显示的名称 |
| text | String | - | 按钮显示的文字 |
| icon | String | - | 按钮图标（支持 emoji、HTML、SVG） |
| shortcut | String | - | 快捷键提示 |
| size | String | 'medium' | 按钮尺寸：'small' \| 'medium' \| 'large' |
| variant | String | 'default' | 背景色变体：'default' \| 'primary' \| 'secondary' \| 'danger' |
| textPosition | String | 'right' | 文字位置：'right' \| 'bottom' |
| action | Function | - | 点击时执行的函数 |

## 🎨 新功能详解

### 背景色变体 (variant)

```javascript
// 默认透明背景
{ variant: 'default' }

// 蓝色背景（主要按钮）
{ variant: 'primary' }

// 灰色背景（次要按钮）
{ variant: 'secondary' }

// 红色背景（危险操作）
{ variant: 'danger' }
```

### 文字位置 (textPosition)

```javascript
// 文字在图标右侧（默认）
{ textPosition: 'right' }

// 文字在图标下方
{ textPosition: 'bottom' }
```

### 工具栏背景色

```javascript
const config = {
  backgroundColor: '#f8f9fa',  // 浅灰色背景
  // 或
  backgroundColor: '#e3f2fd',  // 浅蓝色背景
  // 或
  backgroundColor: '#ffffff',  // 白色背景（默认）
  buttons: [...]
}
```

## 示例配置

### 扁平化工具栏示例

```javascript
const flatToolbarConfig = {
  direction: 'horizontal',
  backgroundColor: '#f8f9fa',
  buttons: [
    {
      id: 'new',
      name: '新建',
      text: '新建',
      icon: '📄',
      variant: 'default',
      textPosition: 'right',
      size: 'medium'
    },
    {
      id: 'save',
      name: '保存',
      text: '保存',
      icon: '💾',
      variant: 'primary',
      textPosition: 'right',
      shortcut: 'Ctrl+S',
      size: 'medium'
    },
    { separator: true },
    {
      id: 'delete',
      name: '删除',
      icon: '🗑️',
      variant: 'danger',
      size: 'medium'
    }
  ]
}
```

### 文字在下方的按钮

```javascript
const bottomTextConfig = {
  direction: 'horizontal',
  backgroundColor: '#ffffff',
  buttons: [
    {
      id: 'tool1',
      name: '工具1',
      text: '编辑',
      icon: '✏️',
      textPosition: 'bottom',
      variant: 'default',
      size: 'medium'
    },
    {
      id: 'tool2',
      name: '工具2',
      text: '保存',
      icon: '💾',
      textPosition: 'bottom',
      variant: 'primary',
      size: 'medium'
    }
  ]
}
```

## 🎨 设计特点

### 扁平化风格
- 无边框设计
- 无阴影效果
- 按钮间距为0
- 简洁的视觉效果

### 颜色系统
- **Default**: 透明背景，悬停时浅灰色
- **Primary**: 蓝色背景 (#007bff)，悬停时深蓝色
- **Secondary**: 灰色背景 (#6c757d)，悬停时深灰色
- **Danger**: 红色背景 (#dc3545)，悬停时深红色

## 事件

### @button-click

```javascript
const handleButtonClick = (button) => {
  console.log('按钮信息:', {
    id: button.id,
    variant: button.variant,
    textPosition: button.textPosition
  })
}
```

## 开发和运行

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建项目
npm run build
```

## 更新日志

### v2.0.0
- 🎨 采用扁平化设计风格
- ➕ 新增背景色变体支持
- ➕ 新增文字位置控制
- ➕ 新增工具栏背景色自定义
- 🔧 按钮间距调整为0
- 🔧 移除边框和阴影效果

### v1.0.0
- 🎉 初始版本发布
- ✅ 基础工具栏功能
- ✅ 水平/垂直布局
- ✅ 按钮分组和分隔符

## 许可证

MIT License
