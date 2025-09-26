[根目录](../../CLAUDE.md) > [src](../) > **store**

# Store 模块文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化 Store 模块文档

## 模块职责

Store 模块负责整个应用的状态管理，使用 Vuex 实现集中式的状态存储。该模块包含应用状态、设置状态和用户状态三个主要模块，提供了可预测的状态管理模式。

## 入口与启动

### 主要入口文件
- `index.js` - Store 主配置文件
- `getters.js` - 全局 Getters
- `modules/` - 模块化状态管理

### 模块结构
```
store/
├── index.js              # Store 主配置
├── getters.js            # 全局 Getters
└── modules/              # 状态模块
    ├── app.js            # 应用状态
    ├── settings.js        # 设置状态
    └── user.js           # 用户状态
```

## 对外接口

### Store 主配置
**路径**: `src/store/index.js`

**导出内容**:
- `store`: Vuex.Store 实例

### 模块接口

#### App 模块
**路径**: `src/store/modules/app.js`

**State**:
- `sidebar`: 侧边栏状态
- `device`: 设备类型

**Actions**:
- `toggleSideBar`: 切换侧边栏
- `closeSideBar`: 关闭侧边栏
- `toggleDevice`: 切换设备类型

#### Settings 模块
**路径**: `src/store/modules/settings.js`

**State**:
- `fixedHeader`: 固定头部
- `showSettings`: 显示设置面板
- `showTagsView`: 显示标签视图
- `showSidebarLogo`: 显示侧边栏Logo
- `sidebarTextTheme`: 侧边栏文字主题

**Actions**:
- `changeSetting`: 修改设置

#### User 模块
**路径**: `src/store/modules/user.js`

**State**:
- `token`: 用户令牌
- `name`: 用户姓名
- `avatar`: 用户头像
- `roles`: 用户角色
- `introduction`: 用户介绍

**Actions**:
- `login`: 用户登录
- `getInfo`: 获取用户信息
- `logout`: 用户退出
- `resetToken`: 重置令牌

## 关键依赖与配置

### 依赖项
- **Vuex**: 状态管理库
- **Vue**: 核心框架

### 配置结构
```javascript
const store = new Vuex.Store({
  modules: {
    app,
    settings,
    user
  },
  getters
})
```

## 数据模型

### App 模块数据结构
```javascript
{
  sidebar: {
    opened: boolean,           // 侧边栏是否展开
    withoutAnimation: boolean   // 是否禁用动画
  },
  device: 'desktop' | 'mobile'  // 设备类型
}
```

### Settings 模块数据结构
```javascript
{
  fixedHeader: boolean,        // 是否固定头部
  showSettings: boolean,       // 是否显示设置面板
  showTagsView: boolean,       // 是否显示标签视图
  showSidebarLogo: boolean,    // 是否显示侧边栏Logo
  sidebarTextTheme: string     // 侧边栏文字主题
}
```

### User 模块数据结构
```javascript
{
  token: string,              // 用户令牌
  name: string,               // 用户姓名
  avatar: string,             // 用户头像
  roles: string[],            // 用户角色
  introduction: string        // 用户介绍
}
```

### 全局 Getters
```javascript
{
  sidebar: state => state.app.sidebar,
  device: state => state.app.device,
  token: state => state.user.token,
  avatar: state => state.user.avatar,
  name: state => state.user.name,
  roles: state => state.user.roles,
  fixedHeader: state => state.settings.fixedHeader,
  showSettings: state => state.settings.showSettings,
  showTagsView: state => state.settings.showTagsView,
  showSidebarLogo: state => state.settings.showSidebarLogo,
  sidebarTextTheme: state => state.settings.sidebarTextTheme
}
```

## 测试与质量

### 当前状态
- ❌ 缺少单元测试
- ❌ 缺少集成测试
- ❌ 缺少状态管理测试

### 建议测试覆盖
1. **App 模块测试**
   - 侧边栏状态切换
   - 设备类型检测
   - Action 触发

2. **Settings 模块测试**
   - 设置修改
   - 持久化存储
   - 默认值处理

3. **User 模块测试**
   - 用户登录流程
   - 令牌管理
   - 权限验证

## 常见问题 (FAQ)

### Q: 如何添加新的状态模块？
A: 在 `modules/` 目录下创建新的模块文件，然后在主配置中注册。

### Q: 如何持久化状态？
A: 可以使用 vuex-persistedstate 插件或手动处理 localStorage。

### Q: 如何在组件中使用状态？
A: 使用 `this.$store.state` 访问状态，使用 `this.$store.dispatch` 触发 Action。

### Q: 如何监听状态变化？
A: 使用计算属性或 `this.$store.watch` 方法。

### Q: 如何重置状态？
A: 每个模块应该提供重置 Action，或者使用 `store.replaceState`。

## 相关文件清单

### 核心文件
- `/src/store/index.js` - Store 主配置
- `/src/store/getters.js` - 全局 Getters
- `/src/store/modules/app.js` - 应用状态
- `/src/store/modules/settings.js` - 设置状态
- `/src/store/modules/user.js` - 用户状态

### 相关文件
- `/src/permission.js` - 权限控制
- `/src/utils/auth.js` - 认证工具

## 开发指南

### 状态管理最佳实践
1. **模块化**: 按功能划分状态模块
2. **单一数据源**: 状态应该集中管理
3. **只读状态**: 直接修改状态应该通过 Mutations
4. **异步操作**: 使用 Actions 处理异步逻辑

### 新增状态模块步骤
1. 创建模块文件
2. 定义 state、mutations、actions
3. 添加必要的 getters
4. 在主配置中注册模块
5. 编写测试用例

### 模块结构模板
```javascript
// src/store/modules/example.js
const state = {
  // 状态数据
}

const mutations = {
  // 同步修改状态
}

const actions = {
  // 异步操作
}

const getters = {
  // 计算属性
}

export default {
  namespaced: true,  // 启用命名空间
  state,
  mutations,
  actions,
  getters
}
```

### 状态持久化
```javascript
// 使用 localStorage 持久化用户状态
const state = {
  token: localStorage.getItem('token') || '',
  // ...
}

const mutations = {
  SET_TOKEN: (state, token) => {
    state.token = token
    localStorage.setItem('token', token)
  }
}
```

## 示例代码

### Store 主配置
```javascript
import Vue from 'vue'
import Vuex from 'vuex'
import getters from './getters'
import app from './modules/app'
import settings from './modules/settings'
import user from './modules/user'

Vue.use(Vuex)

const store = new Vuex.Store({
  modules: {
    app,
    settings,
    user
  },
  getters
})

export default store
```

### App 模块实现
```javascript
import Cookies from 'js-cookie'

const state = {
  sidebar: {
    opened: Cookies.get('sidebarStatus') ? !!+Cookies.get('sidebarStatus') : true,
    withoutAnimation: false
  },
  device: 'desktop'
}

const mutations = {
  TOGGLE_SIDEBAR: state => {
    state.sidebar.opened = !state.sidebar.opened
    state.sidebar.withoutAnimation = false
    if (state.sidebar.opened) {
      Cookies.set('sidebarStatus', 1)
    } else {
      Cookies.set('sidebarStatus', 0)
    }
  },
  CLOSE_SIDEBAR: (state, withoutAnimation) => {
    Cookies.set('sidebarStatus', 0)
    state.sidebar.opened = false
    state.sidebar.withoutAnimation = withoutAnimation
  },
  TOGGLE_DEVICE: (state, device) => {
    state.device = device
  }
}

const actions = {
  toggleSideBar({ commit }) {
    commit('TOGGLE_SIDEBAR')
  },
  closeSideBar({ commit }, { withoutAnimation }) {
    commit('CLOSE_SIDEBAR', withoutAnimation)
  },
  toggleDevice({ commit }, device) {
    commit('TOGGLE_DEVICE', device)
  }
}

export default {
  namespaced: true,
  state,
  mutations,
  actions
}
```

### 在组件中使用
```javascript
// 访问状态
computed: {
  sidebar() {
    return this.$store.state.app.sidebar
  }
}

// 访问 getters
computed: {
  token() {
    return this.$store.getters.token
  }
}

// 触发 action
methods: {
  toggleSideBar() {
    this.$store.dispatch('app/toggleSideBar')
  },
  async login() {
    try {
      await this.$store.dispatch('user/login', this.loginForm)
      this.$router.push('/')
    } catch (error) {
      // 处理错误
    }
  }
}

// 提交 mutation
methods: {
  updateUser() {
    this.$store.commit('user/SET_NAME', 'New Name')
  }
}
```