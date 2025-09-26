# Vue Admin Template 项目文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化项目架构文档，完成全仓清点和模块扫描

## 项目愿景

Vue Admin Template 是一个基于 Vue 2.6.x + Element UI 的轻量级后台管理系统模板，旨在为开发者提供一个开箱即用的后台管理框架基础。

## 架构总览

### 技术栈
- **前端框架**: Vue 2.6.10
- **UI组件库**: Element UI 2.13.2
- **状态管理**: Vuex 3.1.0
- **路由管理**: Vue Router 3.0.6
- **HTTP请求**: Axios 0.18.1
- **构建工具**: Vue CLI 4.4.4
- **测试框架**: Jest
- **代码规范**: ESLint

### 项目结构

#### 实际项目结构
```
vue-admin-template/
├── build/                  # 构建相关脚本
├── mock/                   # 项目mock 模拟数据
├── public/                 # 静态资源 (替代static目录)
│   ├── favicon.ico        # favicon图标
│   └── index.html         # html模板
├── src/                    # 源代码
│   ├── api/               # 所有请求接口
│   ├── assets/            # 主题 字体等静态资源
│   ├── components/        # 全局公用组件
│   ├── icons/             # 项目所有 svg icons
│   ├── layout/            # 布局组件 (新增)
│   ├── router/            # 路由配置
│   ├── store/             # 全局 store管理
│   ├── styles/            # 全局样式
│   ├── utils/             # 全局公用方法
│   ├── views/             # view 页面组件
│   ├── App.vue            # 入口页面
│   ├── main.js            # 入口 加载组件 初始化等
│   ├── permission.js      # 权限管理
│   └── settings.js        # 全局配置
├── tests/                 # 测试文件 (新增)
├── .gitignore             # git 忽略项
├── babel.config.js        # babel-loader 配置
├── jest.config.js         # jest 测试配置
├── jsconfig.json          # JS项目配置
├── package.json           # package.json
├── postcss.config.js      # PostCSS 配置
├── vue.config.js          # Vue CLI 配置 (替代config目录)
└── README.md
```

#### 与传统结构的差异说明
相比于传统的 Vue 项目结构，本项目有以下特点：

**✅ 已实现的模块:**
- `build/` - 构建相关脚本
- `src/api/` - 所有请求接口
- `src/assets/` - 静态资源
- `src/components/` - 全局公用组件
- `src/icons/` - 项目所有 svg icons
- `src/layout/` - 布局组件系统
- `src/router/` - 路由配置
- `src/store/` - 全局 store管理
- `src/styles/` - 全局样式
- `src/utils/` - 全局公用方法
- `src/views/` - 页面组件
- `mock/` - 项目mock 模拟数据
- `tests/` - 单元测试

**❌ 未实现的模块:**
- `src/directive/` - 全局指令 (可扩展)
- `src/filters/` - 全局 filter (可扩展)
- `src/lang/` - 国际化 language (可扩展)
- `src/vendor/` - 公用vendor (现代化构建工具已不需要)
- `static/` - 已被 `public/` 替代

**🔄 配置文件差异:**
- 使用 `vue.config.js` 替代 `config/` 目录
- 使用 `babel.config.js` 替代 `.babelrc`
- 使用内置 ESLint 配置替代独立 `.eslintrc.js`

## 模块结构图

```mermaid
graph TD
    A["(根) Vue Admin Template"] --> B["src"];
    A --> Mock["mock"];
    A --> Build["build"];
    A --> Public["public"];
    A --> Tests["tests"];
    
    B --> C["api"];
    B --> D["assets"];
    B --> E["components"];
    B --> Icons["icons"];
    B --> F["layout"];
    B --> G["router"];
    B --> H["store"];
    B --> I["styles"];
    B --> J["utils"];
    B --> K["views"];

    C --> M["user.js"];
    C --> N["table.js"];

    D --> Assets1["404_images"];

    E --> O["Breadcrumb"];
    E --> P["Hamburger"];
    E --> Q["SvgIcon"];

    Icons --> IconsIndex["index.js"];
    Icons --> SVG["svg"];

    F --> R["components"];
    F --> S["index.vue"];
    F --> Mixin["mixin"];

    G --> T["index.js"];

    H --> U["modules"];
    H --> V["index.js"];
    H --> W["getters.js"];

    I --> Styles1["index.scss"];
    I --> Styles2["variables.scss"];
    I --> Styles3["mixin.scss"];

    K --> X["dashboard"];
    K --> Y["login"];
    K --> Z["table"];
    K --> AA["form"];
    K --> BB["nested"];
    K --> CC["tree"];
    K --> DD["404"];

    Mock --> MockIndex["index.js"];
    Mock --> MockServer["mock-server.js"];
    Mock --> MockTable["table.js"];
    Mock --> MockUser["user.js"];

    Public --> Favicon["favicon.ico"];
    Public --> HTML["index.html"];

    Tests --> EE["unit"];

    click M "./src/api/CLAUDE.md" "查看 api 模块文档"
    click E "./src/components/CLAUDE.md" "查看 components 模块文档"
    click F "./src/layout/CLAUDE.md" "查看 layout 模块文档"
    click G "./src/router/CLAUDE.md" "查看 router 模块文档"
    click H "./src/store/CLAUDE.md" "查看 store 模块文档"
    click J "./src/utils/CLAUDE.md" "查看 utils 模块文档"
    click K "./src/views/CLAUDE.md" "查看 views 模块文档"
    click Tests "./tests/CLAUDE.md" "查看 tests 模块文档"
```

## 模块索引

| 模块路径 | 职责描述 | 语言 | 入口文件 | 测试覆盖 | 配置文件 |
|---------|---------|------|---------|---------|---------|
| `build/` | 构建相关脚本 | JavaScript | index.js | ❌ | ❌ |
| `mock/` | Mock数据模拟 | JavaScript | index.js | ❌ | mock-server.js |
| `src/api` | API接口层，封装所有后端请求 | JavaScript | user.js, table.js | ❌ | ❌ |
| `src/assets` | 静态资源文件 | Mixed | - | ❌ | ❌ |
| `src/components` | 公共组件库 | Vue.js | - | ✅ | ❌ |
| `src/icons` | SVG图标管理 | JavaScript/SVG | index.js | ❌ | svgo.yml |
| `src/layout` | 布局组件，包含侧边栏、导航栏等 | Vue.js | index.vue | ❌ | ❌ |
| `src/router` | 路由配置管理 | JavaScript | index.js | ❌ | ❌ |
| `src/store` | Vuex状态管理 | JavaScript | index.js | ❌ | ❌ |
| `src/styles` | 全局样式文件 | SCSS | index.scss | ❌ | ❌ |
| `src/utils` | 工具函数库 | JavaScript | index.js | ✅ | ❌ |
| `src/views` | 页面组件 | Vue.js | dashboard/index.vue | ❌ | ❌ |
| `tests` | 单元测试 | JavaScript | Jest配置 | ✅ | jest.config.js |

## 运行与开发

### 开发环境
```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

### 构建部署
```bash
# 构建测试环境
npm run build:stage

# 构建生产环境
npm run build:prod

# 预览构建结果
npm run preview
```

### 代码检查
```bash
# 代码格式检查
npm run lint

# 代码格式检查并自动修复
npm run lint -- --fix
```

### 测试
```bash
# 运行单元测试
npm run test:unit

# 运行CI测试（包含代码检查）
npm run test:ci
```

## 测试策略

### 测试配置
- **测试框架**: Jest
- **测试覆盖率**: src/utils 和 src/components 目录
- **测试文件位置**: tests/unit/
- **测试匹配模式**: **/tests/unit/**/*.spec.(js|jsx|ts|tsx)

### 测试覆盖情况
- ✅ Utils模块：validate.js, param2Obj.js, parseTime.js, formatTime.js
- ✅ Components模块：Breadcrumb, Hamburger, SvgIcon
- ❌ API模块：user.js, table.js
- ❌ Store模块：app.js, settings.js, user.js
- ❌ Views模块：各页面组件

## 编码规范

### JavaScript规范
- 使用 ESLint 进行代码检查
- 配置文件：.eslintrc.js（通过Vue CLI生成）
- 支持的扩展名：.js, .vue

### Vue组件规范
- 组件名使用 PascalCase
- Props 定义详细类型和默认值
- 使用单文件组件（.vue）格式

### 样式规范
- 使用 SCSS 预处理器
- 全局样式：src/styles/index.scss
- 主题变量：src/styles/variables.scss
- 混合宏：src/styles/mixin.scss

## 原始项目结构对比

### 原始介绍中的项目结构
```
├── build                      // 构建相关  
├── config                     // 配置相关
├── src                        // 源代码
│   ├── api                    // 所有请求
│   ├── assets                 // 主题 字体等静态资源
│   ├── components             // 全局公用组件
│   ├── directive              // 全局指令
│   ├── filtres                // 全局 filter
│   ├── icons                  // 项目所有 svg icons
│   ├── lang                   // 国际化 language
│   ├── mock                   // 项目mock 模拟数据
│   ├── router                 // 路由
│   ├── store                  // 全局 store管理
│   ├── styles                 // 全局样式
│   ├── utils                  // 全局公用方法
│   ├── vendor                 // 公用vendor
│   ├── views                   // view
│   ├── App.vue                // 入口页面
│   ├── main.js                // 入口 加载组件 初始化等
│   └── permission.js          // 权限管理
├── static                     // 第三方不打包资源
│   └── Tinymce                // 富文本
├── .babelrc                   // babel-loader 配置
├── eslintrc.js                // eslint 配置项
├── .gitignore                 // git 忽略项
├── favicon.ico                // favicon图标
├── index.html                 // html模板
└── package.json               // package.json
```

### 结构变化说明

| 原始结构 | 实际结构 | 变化说明 |
|---------|---------|---------|
| `config/` | `vue.config.js` | 使用 Vue CLI 统一配置文件 |
| `src/directive/` | ❌ 未实现 | 可根据需要扩展全局指令 |
| `src/filtres/` | ❌ 未实现 | 可根据需要扩展全局过滤器 |
| `src/lang/` | ❌ 未实现 | 可根据需要扩展国际化 |
| `src/mock/` | `mock/` (根目录) | Mock数据移至根目录独立管理 |
| `src/vendor/` | ❌ 不需要 | 现代构建工具已处理第三方库 |
| ❌ 无 | `src/layout/` | 新增布局组件系统 |
| ❌ 无 | `src/settings.js` | 新增全局配置文件 |
| `static/` | `public/` | 使用 Vue CLI 标准目录 |
| `.babelrc` | `babel.config.js` | 使用 JS 配置格式 |
| `eslintrc.js` | 内置配置 | 使用 Vue CLI 内置 ESLint |
| `favicon.ico` (根目录) | `public/favicon.ico` | 移至 public 目录 |
| `index.html` (根目录) | `public/index.html` | 移至 public 目录 |
| ❌ 无 | `tests/` | 新增单元测试目录 |
| ❌ 无 | `jest.config.js` | 新增测试配置 |
| ❌ 无 | `postcss.config.js` | 新增 PostCSS 配置 |

### 演进优势

**现代化构建方式:**
- 使用 Vue CLI 简化配置管理
- 标准化的目录结构
- 内置的测试和构建工具

**更好的开发体验:**
- 布局组件系统提供更好的代码组织
- 独立的 Mock 服务便于开发调试
- 完整的测试环境搭建

**可扩展性保留:**
- 预留了 directive、filters、lang 等扩展空间
- 保持了核心的模块化设计理念

## AI 使用指引

### 项目理解
- 这是一个基于 Vue 2 的后台管理系统模板
- 使用 Element UI 作为 UI 组件库
- 包含完整的权限控制系统
- 支持响应式布局

### 开发建议
- 遵循既定的目录结构和命名规范
- 新增页面组件放在 src/views/ 目录下
- 公共组件放在 src/components/ 目录下
- API 接口统一放在 src/api/ 目录下
- 工具函数统一放在 src/utils/ 目录下

### 代码生成提示
- 生成 Vue 组件时，请包含 template、script、style 三个部分
- 使用 Vuex 进行状态管理时，请遵循模块化设计
- 添加 API 接口时，请使用统一的 request 工具
- 添加路由时，请遵循既定的路由配置格式

### 注意事项
- 项目使用 Vue 2.x 版本，请注意与 Vue 3 的语法差异
- 使用 Element UI 组件时，请参考官方文档
- 权限控制在 permission.js 中实现
- 项目支持多语言切换（目前为英文版）

## 相关链接

- [Vue.js 官方文档](https://vuejs.org/)
- [Element UI 官方文档](https://element.eleme.io/)
- [Vue Router 官方文档](https://router.vuejs.org/)
- [Vuex 官方文档](https://vuex.vuejs.org/)
- [Jest 官方文档](https://jestjs.io/)