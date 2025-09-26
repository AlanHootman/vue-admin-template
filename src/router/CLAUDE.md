[根目录](../../CLAUDE.md) > [src](../) > **router**

# Router 模块文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化 Router 模块文档

## 模块职责

Router 模块负责管理整个应用的路由配置，定义页面间的导航规则。该模块使用 Vue Router 实现前端路由，支持动态路由、路由守卫、嵌套路由等高级功能。

## 入口与启动

### 主要入口文件
- `index.js` - 路由配置主文件

### 路由结构
```javascript
export const constantRoutes = [
  // 基础路由配置
]

const createRouter = () => new Router({
  routes: constantRoutes
})

const router = createRouter()

export function resetRouter() {
  // 重置路由
}

export default router
```

## 对外接口

### 路由配置
**路径**: `src/router/index.js`

**导出内容**:
- `constantRoutes`: 基础路由配置数组
- `resetRouter()`: 重置路由的函数
- `router`: Vue Router 实例

### 路由配置示例
```javascript
{
  path: '/dashboard',
  name: 'Dashboard',
  component: () => import('@/views/dashboard/index'),
  meta: {
    title: 'Dashboard',
    icon: 'dashboard'
  }
}
```

## 关键依赖与配置

### 依赖项
- **Vue Router**: 路由管理库
- **Layout**: 布局组件
- **各种页面组件**: 通过懒加载引入

### 路由配置选项
- **mode**: 'hash' (默认，不需要服务器支持)
- **scrollBehavior**: 滚动行为配置
- **routes**: 路由配置数组

### 路由元信息 (meta)
```javascript
meta: {
  title: '页面标题',           // 在侧边栏和面包屑中显示
  icon: '图标名称',            // 侧边栏图标
  roles: ['admin', 'editor'],  // 访问角色控制
  hidden: false,               // 是否在侧边栏隐藏
  breadcrumb: false,           // 是否在面包屑中隐藏
  activeMenu: '/example/list'  // 高亮指定菜单
}
```

## 数据模型

### 路由对象结构
```javascript
{
  path: string,              // 路由路径
  component: Component,       // 路由组件
  name?: string,             // 路由名称
  hidden?: boolean,          // 是否隐藏
  redirect?: string,         // 重定向地址
  children?: RouteConfig[],  // 子路由
  meta?: {
    title?: string,          // 页面标题
    icon?: string,           // 图标
    roles?: string[],        // 角色权限
    breadcrumb?: boolean,    // 面包屑显示
    activeMenu?: string      // 激活菜单
  }
}
```

### 常量路由
- `/login` - 登录页面
- `/404` - 404 页面
- `/dashboard` - 仪表板页面
- `/example` - 示例页面组
- `/form` - 表单页面
- `/nested` - 嵌套路由示例
- `/external-link` - 外部链接

## 测试与质量

### 当前状态
- ❌ 缺少路由测试
- ❌ 缺少导航测试
- ❌ 缺少权限测试

### 建议测试覆盖
1. **路由配置测试**
   - 路由匹配规则
   - 嵌套路由
   - 动态路由

2. **导航测试**
   - 路由跳转
   - 参数传递
   - 路由守卫

3. **权限测试**
   - 角色权限控制
   - 路由访问控制
   - 页面访问权限

## 常见问题 (FAQ)

### Q: 如何添加新的路由？
A: 在 `constantRoutes` 数组中添加新的路由配置，遵循现有的结构规范。

### Q: 如何实现路由权限控制？
A: 在路由的 `meta.roles` 中配置允许访问的角色，然后在路由守卫中进行权限验证。

### Q: 如何配置懒加载？
A: 使用 `() => import('@/views/component-path')` 语法实现组件的懒加载。

### Q: 如何处理 404 页面？
A: 在路由配置的最后添加 `{ path: '*', redirect: '/404', hidden: true }`。

### Q: 如何修改路由模式？
A: 修改 `createRouter` 配置中的 `mode` 选项，可设置为 'history' 或 'hash'。

## 相关文件清单

### 核心文件
- `/src/router/index.js` - 路由配置主文件

### 相关文件
- `/src/permission.js` - 权限控制
- `/src/layout/index.vue` - 布局组件
- `/src/views/` - 页面组件

### 配置文件
- `/vue.config.js` - Vue CLI 配置

## 开发指南

### 路由配置规范
1. **命名规范**: 路由名称使用 PascalCase
2. **路径规范**: 使用 kebab-case
3. **组件规范**: 使用懒加载
4. **元信息**: 必须包含 title 和 icon

### 添加新路由步骤
1. 创建页面组件
2. 在路由配置中添加路由
3. 配置路由元信息
4. 更新权限控制（如果需要）
5. 测试路由功能

### 嵌套路由配置
```javascript
{
  path: '/parent',
  component: Layout,
  redirect: '/parent/child1',
  children: [
    {
      path: 'child1',
      name: 'Child1',
      component: () => import('@/views/parent/child1'),
      meta: { title: 'Child1' }
    }
  ]
}
```

### 动态路由配置
```javascript
// 动态添加路由
router.addRoute({
  path: '/dynamic',
  component: () => import('@/views/dynamic'),
  name: 'DynamicRoute'
})
```

## 示例代码

### 基础路由配置
```javascript
import Vue from 'vue'
import Router from 'vue-router'

Vue.use(Router)

/* Layout */
import Layout from '@/layout'

export const constantRoutes = [
  {
    path: '/login',
    component: () => import('@/views/login/index'),
    hidden: true
  },
  {
    path: '/404',
    component: () => import('@/views/404'),
    hidden: true
  },
  {
    path: '/',
    component: Layout,
    redirect: '/dashboard',
    children: [{
      path: 'dashboard',
      name: 'Dashboard',
      component: () => import('@/views/dashboard/index'),
      meta: { title: 'Dashboard', icon: 'dashboard' }
    }]
  }
]

const createRouter = () => new Router({
  scrollBehavior: () => ({ y: 0 }),
  routes: constantRoutes
})

const router = createRouter()

export function resetRouter() {
  const newRouter = createRouter()
  router.matcher = newRouter.matcher
}

export default router
```

### 路由守卫配置
```javascript
// src/permission.js
import router from './router'
import store from './store'

router.beforeEach((to, from, next) => {
  if (hasToken()) {
    if (to.path === '/login') {
      next({ path: '/' })
    } else {
      if (hasRoles()) {
        next()
      } else {
        // 获取用户信息
      }
    }
  } else {
    if (whiteList.indexOf(to.path) !== -1) {
      next()
    } else {
      next(`/login?redirect=${to.path}`)
    }
  }
})
```

### 路由导航使用
```javascript
// 编程式导航
this.$router.push('/dashboard')
this.$router.replace('/dashboard')
this.$router.go(-1)

// 命名路由
this.$router.push({ name: 'Dashboard' })

// 带参数路由
this.$router.push({ path: '/user', query: { id: 123 } })
this.$router.push({ name: 'User', params: { id: 123 } })
```