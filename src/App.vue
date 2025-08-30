<template>
    <div id="app">
        <div class="container">
            <h1>ToolbarZ 示例</h1>

            <div class="demo-section">
                <h2>水平工具栏</h2>
                <ToolbarZ :config="horizontalConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>垂直工具栏</h2>
                <ToolbarZ :config="verticalConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>不同尺寸的工具栏</h2>
                <ToolbarZ :config="sizeConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>仅图标工具栏</h2>
                <ToolbarZ :config="iconOnlyConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>背景色变体工具栏</h2>
                <ToolbarZ :config="variantConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>文字位置示例</h2>
                <ToolbarZ :config="textPositionConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>自定义背景色工具栏</h2>
                <ToolbarZ :config="customBgConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>Ribbon 分组工具栏</h2>
                <ToolbarZ :config="ribbonConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>复杂 Ribbon 工具栏</h2>
                <ToolbarZ :config="complexRibbonConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>Toggle 功能示例</h2>
                <ToolbarZ :config="toggleConfig" @button-click="handleButtonClick" />
            </div>

            <div class="demo-section">
                <h2>固定尺寸工具栏</h2>
                <h3>固定宽度600px，高度80px</h3>
                <ToolbarZ :config="horizontalConfig" :width="600" :height="80" @button-click="handleButtonClick" />

                <h3 style="margin-top: 20px;">固定宽度100px，自动高度（垂直）</h3>
                <ToolbarZ :config="verticalConfig" :width="100" @button-click="handleButtonClick" />

                <h3 style="margin-top: 20px;">使用字符串尺寸：50% x 120px</h3>
                <ToolbarZ :config="sizeConfig" width="50%" :height="120" @button-click="handleButtonClick" />
            </div>

            <div class="output">
                <h3>点击输出:</h3>
                <pre>{{ lastClickedButton }}</pre>
            </div>
        </div>
    </div>
</template>

<script>
import { ref } from 'vue'
import ToolbarZ from './component/common/ToolbarZ.vue'

export default {
    name: 'App',
    components: {
        ToolbarZ
    },
    setup() {
        const lastClickedButton = ref('点击任意按钮查看输出...')

        // 水平工具栏配置
        const horizontalConfig = {
            direction: 'horizontal',
            buttons: [
                {
                    id: 'new',
                    name: '新建文件',
                    text: '新建',
                    icon: '📄',
                    shortcut: 'Ctrl+N',
                    size: 'medium'
                },
                {
                    id: 'open',
                    name: '打开文件',
                    text: '打开',
                    icon: '📂',
                    shortcut: 'Ctrl+O',
                    size: 'medium'
                },
                {
                    id: 'save',
                    name: '保存文件',
                    text: '保存',
                    icon: '💾',
                    shortcut: 'Ctrl+S',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'cut',
                    name: '剪切',
                    text: '剪切',
                    icon: '✂️',
                    shortcut: 'Ctrl+X',
                    size: 'medium'
                },
                {
                    id: 'copy',
                    name: '复制',
                    text: '复制',
                    icon: '📋',
                    shortcut: 'Ctrl+C',
                    size: 'medium'
                },
                {
                    id: 'paste',
                    name: '粘贴',
                    text: '粘贴',
                    icon: '📄',
                    shortcut: 'Ctrl+V',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'undo',
                    name: '撤销',
                    text: '撤销',
                    icon: '↩️',
                    shortcut: 'Ctrl+Z',
                    size: 'medium'
                },
                {
                    id: 'redo',
                    name: '重做',
                    text: '重做',
                    icon: '↪️',
                    shortcut: 'Ctrl+Y',
                    size: 'medium'
                }
            ]
        }

        // 垂直工具栏配置
        const verticalConfig = {
            direction: 'vertical',
            buttons: [
                {
                    id: 'bold',
                    name: '粗体',
                    text: '粗体',
                    icon: '𝐁',
                    shortcut: 'Ctrl+B',
                    size: 'medium'
                },
                {
                    id: 'italic',
                    name: '斜体',
                    text: '斜体',
                    icon: '𝐼',
                    shortcut: 'Ctrl+I',
                    size: 'medium'
                },
                {
                    id: 'underline',
                    name: '下划线',
                    text: '下划线',
                    icon: '𝐔',
                    shortcut: 'Ctrl+U',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'align-left',
                    name: '左对齐',
                    text: '左对齐',
                    icon: '⬅️',
                    size: 'medium'
                },
                {
                    id: 'align-center',
                    name: '居中对齐',
                    text: '居中',
                    icon: '↔️',
                    size: 'medium'
                },
                {
                    id: 'align-right',
                    name: '右对齐',
                    text: '右对齐',
                    icon: '➡️',
                    size: 'medium'
                }
            ]
        }

        // 不同尺寸的工具栏配置
        const sizeConfig = {
            direction: 'horizontal',
            buttons: [
                {
                    id: 'small-btn',
                    name: '小按钮',
                    text: '小',
                    icon: '🔹',
                    size: 'small'
                },
                {
                    id: 'medium-btn',
                    name: '中按钮',
                    text: '中',
                    icon: '🔸',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'no-shortcut',
                    name: '无快捷键按钮',
                    text: '无快捷键',
                    icon: '⭕',
                    size: 'medium'
                }
            ]
        }

        // 仅图标工具栏配置
        const iconOnlyConfig = {
            direction: 'horizontal',
            buttons: [
                {
                    id: 'home',
                    name: '首页',
                    icon: '🏠',
                    shortcut: 'Alt+H',
                    size: 'medium'
                },
                {
                    id: 'settings',
                    name: '设置',
                    icon: '⚙️',
                    shortcut: 'Alt+S',
                    size: 'medium'
                },
                {
                    id: 'help',
                    name: '帮助',
                    icon: '❓',
                    shortcut: 'F1',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'text-only',
                    name: '仅文字按钮',
                    text: '仅文字',
                    size: 'medium'
                },
                {
                    id: 'no-icon-no-shortcut',
                    name: '无图标无快捷键',
                    text: '简单按钮',
                    size: 'medium'
                }
            ]
        }

        // 背景色变体工具栏配置
        const variantConfig = {
            direction: 'horizontal',
            backgroundColor: '#f8f9fa',
            buttons: [
                {
                    id: 'default-btn',
                    name: '默认按钮',
                    text: '默认',
                    icon: '⚪',
                    variant: 'default',
                    size: 'medium'
                },
                {
                    id: 'primary-btn',
                    name: '主要按钮',
                    text: '主要',
                    icon: '🔵',
                    variant: 'primary',
                    size: 'medium'
                },
                {
                    id: 'danger-btn',
                    name: '危险按钮',
                    text: '危险',
                    icon: '🔴',
                    variant: 'danger',
                    size: 'medium'
                }
            ]
        }

        // 文字位置示例工具栏配置
        const textPositionConfig = {
            direction: 'horizontal',
            backgroundColor: '#ffffff',
            buttons: [
                {
                    id: 'right-text',
                    name: '文字在右侧',
                    text: '右侧',
                    icon: '📝',
                    textPosition: 'right',
                    size: 'medium'
                },
                {
                    id: 'bottom-text',
                    name: '文字在下方',
                    text: '下方',
                    icon: '📝',
                    textPosition: 'bottom',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'right-primary',
                    name: '主要按钮文字右侧',
                    text: '保存',
                    icon: '💾',
                    textPosition: 'right',
                    variant: 'primary',
                    size: 'medium'
                },
                {
                    id: 'bottom-primary',
                    name: '主要按钮文字下方',
                    text: '删除',
                    icon: '🗑️',
                    textPosition: 'bottom',
                    variant: 'danger',
                    size: 'medium'
                }
            ]
        }

        // 自定义背景色工具栏配置
        const customBgConfig = {
            direction: 'horizontal',
            backgroundColor: '#e3f2fd',
            buttons: [
                {
                    id: 'edit-btn',
                    name: '编辑',
                    text: '编辑',
                    icon: '✏️',
                    variant: 'default',
                    size: 'medium'
                },
                {
                    id: 'save-btn',
                    name: '保存',
                    text: '保存',
                    icon: '💾',
                    variant: 'primary',
                    shortcut: 'Ctrl+S',
                    size: 'medium'
                },
                { separator: true },
                {
                    id: 'delete-btn',
                    name: '删除',
                    icon: '🗑️',
                    variant: 'danger',
                    shortcut: 'Delete',
                    size: 'medium'
                }
            ]
        }

        // Ribbon 分组工具栏配置
        const ribbonConfig = {
            direction: 'horizontal',
            backgroundColor: '#f8f9fa',
            ribbonGroups: [
                {
                    name: '文件',
                    subGroups: [
                        {
                            direction: 'vertical',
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
                                    shortcut: 'Ctrl+S',
                                    size: 'medium'
                                }
                            ]
                        }
                    ]
                },
                {
                    name: '编辑',
                    subGroups: [
                        {
                            direction: 'horizontal',
                            buttons: [
                                {
                                    id: 'cut',
                                    name: '剪切',
                                    icon: '✂️',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'copy',
                                    name: '复制',
                                    icon: '📋',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'paste',
                                    name: '粘贴',
                                    icon: '📄',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        },
                        {
                            direction: 'vertical',
                            buttons: [
                                {
                                    id: 'undo',
                                    name: '撤销',
                                    text: '撤销',
                                    icon: '↩️',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'redo',
                                    name: '重做',
                                    text: '重做',
                                    icon: '↪️',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        },
                        {
                            direction: 'vertical',
                            buttons: [
                                {
                                    id: 'undo',
                                    name: '撤销',
                                    text: '撤销',
                                    icon: '↩️',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'redo',
                                    name: '重做',
                                    text: '重做',
                                    icon: '↪️',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        }
                    ]
                },
                {
                    name: '格式',
                    subGroups: [
                        {
                            direction: 'horizontal',
                            buttons: [
                                {
                                    id: 'bold',
                                    name: '粗体',
                                    icon: '𝐁',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'italic',
                                    name: '斜体',
                                    icon: '𝐼',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'underline',
                                    name: '下划线',
                                    icon: '𝐔',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        }
                    ]
                }
            ]
        }

        // 复杂 Ribbon 工具栏配置
        const complexRibbonConfig = {
            direction: 'horizontal',
            backgroundColor: '#ffffff',
            ribbonGroups: [
                {
                    name: '主页',
                    subGroups: [
                        {
                            direction: 'vertical',
                            buttons: [
                                {
                                    id: 'paste-large',
                                    name: '粘贴',
                                    text: '粘贴',
                                    icon: '📄',
                                    variant: 'primary',
                                    textPosition: 'bottom',
                                    size: 'medium'
                                }
                            ]
                        },
                        {
                            direction: 'vertical',
                            buttons: [
                                {
                                    id: 'cut-small',
                                    name: '剪切',
                                    text: '剪切',
                                    icon: '✂️',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'copy-small',
                                    name: '复制',
                                    text: '复制',
                                    icon: '📋',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        },
                        {
                            direction: 'horizontal',
                            buttons: [
                                {
                                    id: 'format-painter',
                                    name: '格式刷',
                                    icon: '🖌️',
                                    variant: 'default',
                                    size: 'medium'
                                }
                            ]
                        }
                    ]
                },
                {
                    name: '字体',
                    subGroups: [
                        {
                            direction: 'horizontal',
                            buttons: [
                                {
                                    id: 'font-bold',
                                    name: '粗体',
                                    icon: '𝐁',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'font-italic',
                                    name: '斜体',
                                    icon: '𝐼',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'font-underline',
                                    name: '下划线',
                                    icon: '𝐔',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        },
                        {
                            direction: 'horizontal',
                            buttons: [
                                {
                                    id: 'font-color',
                                    name: '字体颜色',
                                    icon: '🎨',
                                    variant: 'danger',
                                    size: 'small'
                                },
                                {
                                    id: 'highlight',
                                    name: '突出显示',
                                    icon: '🖍️',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        }
                    ]
                },
                {
                    name: '段落',
                    subGroups: [
                        {
                            direction: 'vertical',
                            buttons: [
                                {
                                    id: 'bullet-list',
                                    name: '项目符号',
                                    text: '项目符号',
                                    icon: '•',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'number-list',
                                    name: '编号',
                                    text: '编号',
                                    icon: '1.',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        },
                        {
                            direction: 'horizontal',
                            buttons: [
                                {
                                    id: 'align-left',
                                    name: '左对齐',
                                    icon: '⬅️',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'align-center',
                                    name: '居中',
                                    icon: '↔️',
                                    variant: 'default',
                                    size: 'small'
                                },
                                {
                                    id: 'align-right',
                                    name: '右对齐',
                                    icon: '➡️',
                                    variant: 'default',
                                    size: 'small'
                                }
                            ]
                        }
                    ]
                }
            ]
        }

        // Toggle 功能示例配置
        const toggleConfig = {
            direction: 'horizontal',
            backgroundColor: '#f8f9fa',
            buttons: [
                {
                    id: 'bold-toggle',
                    name: '粗体（切换）',
                    text: '粗体',
                    icon: '𝐁',
                    variant: 'default',
                    size: 'medium',
                    toggle: true
                },
                {
                    id: 'italic-toggle',
                    name: '斜体（切换）',
                    text: '斜体',
                    icon: '𝐼',
                    variant: 'default',
                    size: 'medium',
                    toggle: true
                },
                {
                    id: 'underline-toggle',
                    name: '下划线（切换）',
                    text: '下划线',
                    icon: '𝐔',
                    variant: 'primary',
                    size: 'medium',
                    toggle: true
                },
                { separator: true },
                {
                    id: 'normal-button',
                    name: '普通按钮（无Toggle）',
                    text: '普通',
                    icon: '⚪',
                    variant: 'default',
                    size: 'medium'
                },
                {
                    id: 'danger-toggle',
                    name: '危险按钮（切换）',
                    text: '危险',
                    icon: '⚠️',
                    variant: 'danger',
                    size: 'medium',
                    toggle: true
                }
            ]
        }

        const handleButtonClick = (button) => {
            lastClickedButton.value = JSON.stringify({
                id: button.id,
                name: button.name,
                text: button.text,
                shortcut: button.shortcut,
                size: button.size,
                toggle: button.toggle || false,
                toggled: button.toggled,
                clicked_at: new Date().toLocaleTimeString()
            }, null, 2)

            console.log('按钮被点击:', button)
        }

        return {
            horizontalConfig,
            verticalConfig,
            sizeConfig,
            iconOnlyConfig,
            variantConfig,
            textPositionConfig,
            customBgConfig,
            ribbonConfig,
            complexRibbonConfig,
            toggleConfig,
            lastClickedButton,
            handleButtonClick
        }
    }
}
</script>

<style>
#app {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: #333;
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

h1 {
    text-align: center;
    color: #2c3e50;
    margin-bottom: 30px;
}

h2 {
    color: #34495e;
    margin-bottom: 15px;
    border-bottom: 2px solid #3498db;
    padding-bottom: 5px;
}

h3 {
    color: #7f8c8d;
    margin-bottom: 10px;
}

.demo-section {
    margin-bottom: 30px;
    padding: 20px;
    background-color: #666666;
    border-radius: 8px;
    border: 1px solid #e9ecef;
}

.output {
    margin-top: 30px;
    padding: 20px;
    background-color: #2c3e50;
    color: #ecf0f1;
    border-radius: 8px;
}

.output pre {
    background-color: #34495e;
    padding: 15px;
    border-radius: 4px;
    overflow-x: auto;
    white-space: pre-wrap;
    word-wrap: break-word;
}

/* 让垂直工具栏显示在合适的宽度 */
.demo-section:nth-child(3) {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
}

.demo-section:nth-child(3) .toolbar-z {
    width: fit-content;
}
</style>
