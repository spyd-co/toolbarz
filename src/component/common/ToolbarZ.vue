<template>
    <div class="toolbar-z" :class="{ 'vertical': direction === 'vertical', 'ribbon-mode': isRibbonMode }"
        :style="toolbarStyle">
        <!-- Ribbon 分组模式 (仅水平方向) -->
        <div v-if="isRibbonMode && direction === 'horizontal'" class="ribbon-groups">
            <div v-for="(ribbonGroup, groupIndex) in ribbonGroups" :key="groupIndex" class="ribbon-group">
                <div class="ribbon-group-content">
                    <div v-for="(subGroup, subIndex) in ribbonGroup.subGroups" :key="subIndex" class="ribbon-sub-group"
                        :class="{ 'vertical-layout': subGroup.direction === 'vertical' }">
                        <button v-for="(button, buttonIndex) in subGroup.buttons" :key="buttonIndex"
                            class="toolbar-button" :class="[
                                button.size || 'medium',
                                button.variant || 'default',
                                button.textPosition || 'right',
                                { 'icon-only': !button.text, 'text-only': !button.icon }
                            ]" :title="getTooltipText(button)" @click="handleButtonClick(button)">
                            <span v-if="button.icon" class="button-icon" v-html="button.icon"></span>
                            <span v-if="button.text" class="button-text">{{ button.text }}</span>
                        </button>
                    </div>
                </div>
                <div class="ribbon-group-label">{{ ribbonGroup.name }}</div>
            </div>
        </div>

        <!-- 传统分组模式 -->
        <div v-else class="traditional-groups">
            <div v-for="(group, groupIndex) in buttonGroups" :key="groupIndex" class="button-group"
                :class="{ 'group-separator': groupIndex > 0 }">
                <button v-for="(button, buttonIndex) in group" :key="buttonIndex" class="toolbar-button" :class="[
                    button.size || 'medium',
                    button.variant || 'default',
                    button.textPosition || 'right',
                    { 'icon-only': !button.text, 'text-only': !button.icon }
                ]" :title="getTooltipText(button)" @click="handleButtonClick(button)">
                    <span v-if="button.icon" class="button-icon" v-html="button.icon"></span>
                    <span v-if="button.text" class="button-text">{{ button.text }}</span>
                </button>
            </div>
        </div>
    </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
    name: 'ToolbarZ',
    props: {
        config: {
            type: Object,
            required: true,
            validator(value) {
                return value && Array.isArray(value.buttons)
            }
        }
    },
    emits: ['button-click'],
    setup(props, { emit }) {
        const direction = computed(() => props.config.direction || 'horizontal')

        const isRibbonMode = computed(() => {
            return props.config.ribbonGroups && Array.isArray(props.config.ribbonGroups)
        })

        const toolbarStyle = computed(() => {
            return {
                backgroundColor: props.config.backgroundColor || '#ffffff'
            }
        })

        // Ribbon 分组处理
        const ribbonGroups = computed(() => {
            if (!isRibbonMode.value) return []

            return props.config.ribbonGroups.map(group => ({
                name: group.name,
                subGroups: group.subGroups || []
            }))
        })

        // 传统分组处理 (向后兼容)
        const buttonGroups = computed(() => {
            if (isRibbonMode.value) return []

            const groups = []
            let currentGroup = []

            props.config.buttons.forEach(button => {
                if (button.separator && currentGroup.length > 0) {
                    groups.push(currentGroup)
                    currentGroup = []
                }
                if (!button.separator) {
                    currentGroup.push(button)
                }
            })

            if (currentGroup.length > 0) {
                groups.push(currentGroup)
            }

            return groups
        })

        const getTooltipText = (button) => {
            let tooltip = button.name || button.text || ''
            if (button.shortcut) {
                tooltip += tooltip ? ` (${button.shortcut})` : button.shortcut
            }
            return tooltip
        }

        const handleButtonClick = (button) => {
            emit('button-click', button)
            if (button.action && typeof button.action === 'function') {
                button.action()
            }
        }

        return {
            direction,
            isRibbonMode,
            toolbarStyle,
            ribbonGroups,
            buttonGroups,
            getTooltipText,
            handleButtonClick
        }
    }
}
</script>

<style scoped>
.toolbar-z {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 0;
    padding: 4px;
    background-color: #ffffff;
    border: none;
    border-radius: 0;
    box-shadow: none;
}

.toolbar-z.vertical {
    flex-direction: column;
    align-items: stretch;
}

/* Ribbon 模式样式 */
.toolbar-z.ribbon-mode {
    padding: 0;
}

.ribbon-groups {
    display: flex;
    flex-direction: row;
    align-items: stretch;
    gap: 1px;
    width: 100%;
}

.ribbon-group {
    display: flex;
    flex-direction: column;
    align-items: stretch;
    border-right: 1px solid #eeeeee;
    min-height: 80px;
    position: relative;
}

.ribbon-group:last-child {
    border-right: none;
}

.ribbon-group-content {
    display: flex;
    flex-direction: row;
    align-items: stretch;
    padding: 2px 8px 22px 8px;
    flex-grow: 1;
    gap: 4px;
}

.ribbon-sub-group {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 0;
    flex-wrap: wrap;
    margin-right: 4px;
}

.ribbon-sub-group:last-child {
    margin-right: 0;
}

.ribbon-sub-group.vertical-layout {
    flex-direction: column;
    align-items: stretch;
    flex-wrap: nowrap;
}

.ribbon-sub-group.vertical-layout .toolbar-button {
    width: 100%;
    min-width: 50px;
}

.ribbon-group-label {
    position: absolute;
    bottom: 2px;
    left: 0;
    right: 0;
    text-align: center;
    font-size: 11px;
    color: #999;
    background-color: inherit;
    padding: 2px 4px;
    border-top: 1px solid #f8e8f8;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

/* 传统分组样式 */
.traditional-groups {
    display: flex;
    flex-direction: inherit;
    align-items: center;
    gap: 0;
    width: 100%;
}

.button-group {
    display: flex;
    flex-direction: inherit;
    align-items: center;
    gap: 0;
}

.button-group.group-separator {
    margin-left: 4px;
    border-left: 1px solid #e0e0e0;
    padding-left: 4px;
}

.vertical .button-group.group-separator {
    margin-left: 0;
    margin-top: 4px;
    border-left: none;
    border-top: 1px solid #e0e0e0;
    padding-left: 0;
    padding-top: 4px;
}

.toolbar-button {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 4px;
    border: none;
    background-color: transparent;
    color: #333;
    border-radius: 0;
    cursor: pointer;
    font-family: inherit;
    font-size: 14px;
    transition: background-color 0.2s ease;
    outline: none;
}

/* 背景色变体 */
.toolbar-button.default {
    background-color: transparent;
}

.toolbar-button.primary {
    background-color: #3b89ff;
    color: #ffffff;
}

.toolbar-button.secondary {
    background-color: #7e7e7e;
    color: #ffffff;
}

.toolbar-button.danger {
    background-color: #e75454;
    color: #ffffff;
}

/* 悬停效果 */
.toolbar-button.default:hover {
    background-color: #e2eef7;
}

.toolbar-button.primary:hover {
    background-color: #6b8aa8;
}

.toolbar-button.secondary:hover {
    background-color: #757d84;
}

.toolbar-button.danger:hover {
    background-color: #b3717c;
}

.toolbar-button:active {
    opacity: 0.8;
}

.toolbar-button:focus {
    box-shadow: 0 0 0 1px rgba(0, 123, 255, 0.5);
}

/* 按钮尺寸 */
.toolbar-button.small {
    padding: 4px 6px;
    font-size: 12px;
    min-height: 24px;
}

.toolbar-button.medium {
    padding: 6px 8px;
    font-size: 12px;
    min-height: 32px;
}

.toolbar-button.large {
    padding: 8px 12px;
    font-size: 12px;
    min-height: 40px;
}

/* 大号按钮文字在下方时调整字号和间距 */
.toolbar-button.large.bottom {
    padding: 6px 8px;
    font-size: 12px;
    max-height: 50px;
    margin-top: 5px;
}

.toolbar-button.large.bottom .button-text {
    font-size: 12px;
    margin-top: 4px;
}

/* 仅图标按钮 */
.toolbar-button.icon-only.small {
    padding: 4px;
    width: 24px;
}

.toolbar-button.icon-only.medium {
    padding: 6px;
    width: 32px;
}

.toolbar-button.icon-only.large {
    padding: 8px;
    width: 40px;
}

/* 仅文字按钮 */
.toolbar-button.text-only {
    min-width: auto;
}

.button-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    line-height: 1;
}

.button-text {
    white-space: nowrap;
    line-height: 1;
}

/* 文字位置 - 右方（默认） */
.toolbar-button.right {
    flex-direction: row;
}

/* 文字位置 - 下方 */
.toolbar-button.bottom {
    flex-direction: column;
    gap: 2px;
}

/* 垂直布局时的按钮调整 */
.vertical .toolbar-button {
    width: 100%;
    justify-content: flex-start;
}

.vertical .toolbar-button.icon-only {
    justify-content: center;
}

.vertical .toolbar-button.bottom {
    justify-content: center;
}

/* 图标样式 */
.button-icon svg,
.button-icon img {
    width: 16px;
    height: 16px;
    display: block;
}

.toolbar-button.small .button-icon svg,
.toolbar-button.small .button-icon img {
    width: 14px;
    height: 14px;
}

.toolbar-button.large .button-icon svg,
.toolbar-button.large .button-icon img {
    width: 18px;
    height: 18px;
}

/* 禁用状态 */
.toolbar-button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

.toolbar-button:disabled:hover {
    background-color: transparent;
}

.toolbar-button.primary:disabled:hover,
.toolbar-button.secondary:disabled:hover,
.toolbar-button.danger:disabled:hover {
    background-color: inherit;
}
</style>
