[根目录](../../CLAUDE.md) > [src](../) > **api**

# API 模块文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化 API 模块文档

## 模块职责

API 模块负责封装所有与后端服务器的 HTTP 请求，提供统一的接口调用方式。该模块使用 axios 进行网络请求，并集成了请求/响应拦截器，处理认证、错误处理等通用逻辑。

## 入口与启动

该模块没有统一的入口文件，每个功能模块都有独立的 API 文件：

- `user.js` - 用户相关接口
- `table.js` - 表格数据相关接口

## 对外接口

### user.js 接口
```javascript
// 用户登录
export function login(data) {
  return request({
    url: '/vue-admin-template/user/login',
    method: 'post',
    data
  })
}

// 获取用户信息
export function getInfo(token) {
  return request({
    url: '/vue-admin-template/user/info',
    method: 'get',
    params: { token }
  })
}

// 用户退出
export function logout() {
  return request({
    url: '/vue-admin-template/user/logout',
    method: 'post'
  })
}
```

### table.js 接口
```javascript
// 获取表格数据
export function getList(params) {
  return request({
    url: '/vue-admin-template/table/list',
    method: 'get',
    params
  })
}
```

## 关键依赖与配置

### 依赖项
- **request**: '@/utils/request' - 统一的 HTTP 请求工具

### 请求配置
- **Base URL**: 通过环境变量 `process.env.VUE_APP_BASE_API` 配置
- **超时时间**: 5000ms
- **认证方式**: 通过 `X-Token` 请求头传递认证令牌

### 响应格式
```javascript
{
  code: 20000,    // 状态码，20000 表示成功
  data: {},       // 响应数据
  message: ''     // 响应消息
}
```

## 数据模型

### 用户登录请求
```javascript
{
  username: string,    // 用户名
  password: string     // 密码
}
```

### 用户信息响应
```javascript
{
  code: 20000,
  data: {
    token: string,           // 认证令牌
    name: string,            // 用户姓名
    avatar: string,          // 头像URL
    roles: string[],        // 用户角色
    introduction: string     // 用户介绍
  }
}
```

### 表格数据响应
```javascript
{
  code: 20000,
  data: {
    total: number,           // 总记录数
    items: Array[Object]     // 数据项数组
  }
}
```

## 测试与质量

### 当前状态
- ❌ 缺少单元测试
- ❌ 缺少接口测试
- ❌ 缺少错误处理测试

### 建议测试覆盖
1. **登录接口测试**
   - 正常登录流程
   - 错误用户名/密码
   - 网络异常处理

2. **用户信息接口测试**
   - 有效令牌
   - 无效令牌
   - 过期令牌

3. **表格接口测试**
   - 正常数据获取
   - 分页参数测试
   - 筛选参数测试

## 常见问题 (FAQ)

### Q: 如何添加新的 API 接口？
A: 在对应的模块文件中添加新的接口函数，遵循现有的命名规范和返回格式。

### Q: 如何处理不同的环境？
A: 通过环境变量 `VUE_APP_BASE_API` 来配置不同环境的 API 地址。

### Q: 如何处理上传文件？
A: 需要在 request 配置中添加文件上传相关的配置，设置正确的 Content-Type。

### Q: 如何处理接口错误？
A: 统一的错误处理在 `src/utils/request.js` 中的响应拦截器中实现。

## 相关文件清单

### 核心文件
- `/src/api/user.js` - 用户相关接口
- `/src/api/table.js` - 表格数据接口

### 依赖文件
- `/src/utils/request.js` - HTTP 请求工具
- `/src/utils/auth.js` - 认证工具

### 配置文件
- `/vue.config.js` - Vue CLI 配置
- `/.env.development` - 开发环境变量
- `/.env.production` - 生产环境变量

## 开发指南

### 新增 API 接口步骤
1. 在对应的模块文件中添加接口函数
2. 确保接口遵循统一的命名规范
3. 添加必要的 JSDoc 注释
4. 编写对应的单元测试

### 接口命名规范
- 使用动词开头（get、post、put、delete 等）
- 采用驼峰命名法
- 函数名应该清晰表达接口功能

### 错误处理规范
- 所有接口都应该处理网络错误
- 统一的错误码和错误信息
- 提供用户友好的错误提示