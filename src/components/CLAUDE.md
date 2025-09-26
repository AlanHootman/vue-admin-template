[根目录](../../CLAUDE.md) > [src](../) > **components**

# Components 模块文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化 Components 模块文档

## 模块职责

Components 模块包含项目中所有可复用的公共组件。这些组件不依赖于具体的业务逻辑，可以在项目的任何地方使用，提供了一致的用户界面体验。

## 入口与启动

该模块没有统一的入口文件，每个组件都是独立的：

- `Breadcrumb/` - 面包屑导航组件
- `Hamburger/` - 汉堡菜单按钮组件
- `SvgIcon/` - SVG 图标组件

## 对外接口

### Breadcrumb 组件
**路径**: `src/components/Breadcrumb/index.vue`

**Props**:
- 无特殊 Props

**功能**: 显示当前页面的面包屑导航路径

### Hamburger 组件
**路径**: `src/components/Hamburger/index.vue`

**Props**:
- `isActive`: Boolean - 控制汉堡菜单的激活状态

**Events**:
- `toggleClick`: 点击事件，用于切换菜单状态

**功能**: 提供可点击的汉堡菜单按钮，用于控制侧边栏的展开/收起

### SvgIcon 组件
**路径**: `src/components/SvgIcon/index.vue`

**Props**:
- `iconClass`: String - SVG 图标的类名
- `className`: String - 组件的类名

**功能**: 渲染 SVG 图标，支持通过 iconClass 指定图标

## 关键依赖与配置

### 依赖项
- **Vue**: 核心框架
- **Element UI**: UI 组件库（间接依赖）

### 配置文件
- **无特殊配置**: 组件都是独立的，不需要额外配置

## 数据模型

### Breadcrumb 数据结构
```javascript
// 面包屑数据通常从路由中获取
{
  path: '/dashboard',      // 路由路径
  meta: {
    title: 'Dashboard'     // 显示标题
  }
}
```

### Hamburger 状态
```javascript
{
  isActive: false          // 菜单激活状态
}
```

### SvgIcon 配置
```javascript
{
  iconClass: 'dashboard',  // 图标名称
  className: 'custom-icon' // 自定义样式类
}
```

## 测试与质量

### 当前测试覆盖
- ✅ Breadcrumb.spec.js - 面包屑组件测试
- ✅ Hamburger.spec.js - 汉堡菜单组件测试
- ✅ SvgIcon.spec.js - SVG 图标组件测试

### 测试内容
1. **Breadcrumb 测试**
   - 组件渲染
   - 面包屑显示

2. **Hamburger 测试**
   - 点击事件触发
   - 样式切换

3. **SvgIcon 测试**
   - 图标渲染
   - 类名应用

## 常见问题 (FAQ)

### Q: 如何添加新的公共组件？
A: 在 `src/components/` 目录下创建新的组件文件夹，包含 `index.vue` 文件和对应的测试文件。

### Q: 组件命名规范是什么？
A: 组件文件夹使用 PascalCase（如：Breadcrumb），组件名使用 PascalCase（如：Breadcrumb）。

### Q: 如何在组件中使用 Element UI？
A: 在项目中已经全局引入了 Element UI，可以直接在组件中使用。

### Q: 组件的样式应该如何组织？
A: 组件的样式应该写在组件文件的 `<style>` 标签中，使用 scoped 属性避免样式污染。

## 相关文件清单

### 核心组件
- `/src/components/Breadcrumb/index.vue` - 面包屑导航组件
- `/src/components/Hamburger/index.vue` - 汉堡菜单按钮组件
- `/src/components/SvgIcon/index.vue` - SVG 图标组件

### 测试文件
- `/tests/unit/components/Breadcrumb.spec.js` - 面包屑组件测试
- `/tests/unit/components/Hamburger.spec.js` - 汉堡菜单组件测试
- `/tests/unit/components/SvgIcon.spec.js` - SVG 图标组件测试

### 相关资源
- `/src/icons/` - SVG 图标资源
- `/src/styles/` - 全局样式文件

## 开发指南

### 新增组件步骤
1. 在 `src/components/` 目录下创建组件文件夹
2. 创建 `index.vue` 文件
3. 编写组件的逻辑和模板
4. 添加组件的样式
5. 创建对应的测试文件
6. 编写测试用例

### 组件设计原则
1. **单一职责**: 每个组件只负责一个功能
2. **可复用性**: 组件应该可以在不同场景下使用
3. **可配置性**: 通过 Props 提供配置选项
4. **可访问性**: 考虑无障碍访问

### Props 设计规范
- 使用详细的类型定义
- 提供默认值
- 添加必要的验证
- 编写清晰的文档注释

### Events 设计规范
- 使用动词命名事件
- 提供清晰的事件参数
- 遵循 Vue 的事件命名约定

### 样式规范
- 使用 scoped 样式
- 遵循 BEM 命名规范
- 使用 SCSS 预处理器
- 响应式设计考虑

## 示例代码

### 基本组件结构
```vue
<template>
  <div class="component-name">
    <!-- 组件内容 -->
  </div>
</template>

<script>
export default {
  name: 'ComponentName',
  props: {
    // Props 定义
    prop1: {
      type: String,
      default: '',
      required: false
    }
  },
  data() {
    return {
      // 组件数据
    }
  },
  methods: {
    // 组件方法
  }
}
</script>

<style lang="scss" scoped>
.component-name {
  // 组件样式
}
</style>
```

### 使用示例
```vue
<template>
  <div>
    <breadcrumb />
    <hamburger :is-active="sidebar.opened" @toggleClick="toggleSideBar" />
    <svg-icon icon-class="dashboard" />
  </div>
</template>

<script>
import Breadcrumb from '@/components/Breadcrumb'
import Hamburger from '@/components/Hamburger'
import SvgIcon from '@/components/SvgIcon'

export default {
  components: {
    Breadcrumb,
    Hamburger,
    SvgIcon
  },
  computed: {
    sidebar() {
      return this.$store.state.app.sidebar
    }
  },
  methods: {
    toggleSideBar() {
      this.$store.dispatch('app/toggleSideBar')
    }
  }
}
</script>
```