[根目录](../../CLAUDE.md) > [src](../) > **utils**

# Utils 模块文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化 Utils 模块文档

## 模块职责

Utils 模块包含项目中所有可复用的工具函数，提供了通用功能的支持，包括认证、请求处理、验证、时间处理等功能。

## 入口与启动

### 主要入口文件
- `index.js` - 工具函数导出
- `auth.js` - 认证相关工具
- `request.js` - HTTP 请求工具
- `validate.js` - 数据验证工具
- `get-page-title.js` - 页面标题处理
- `index.js` - 其他工具函数

### 文件结构
```
utils/
├── auth.js              # 认证工具
├── get-page-title.js    # 页面标题处理
├── index.js             # 工具函数导出
├── request.js           # HTTP 请求工具
└── validate.js          # 数据验证工具
```

## 对外接口

### 工具函数导出
**路径**: `src/utils/index.js`

**导出内容**:
- `parseTime`: 时间解析函数
- `formatTime`: 时间格式化函数
- `getQueryString`: 获取查询参数
- `param2Obj`: URL 参数转对象
- `obj2Param`: 对象转 URL 参数

### 认证工具
**路径**: `src/utils/auth.js`

**导出内容**:
- `getToken()`: 获取认证令牌
- `setToken(token)`: 设置认证令牌
- `removeToken()`: 移除认证令牌

### 请求工具
**路径**: `src/utils/request.js`

**导出内容**:
- `service`: axios 实例

### 验证工具
**路径**: `src/utils/validate.js`

**导出内容**:
- `validUsername(username)`: 验证用户名
- `validURL(url)`: 验证 URL
- `validEmail(email)`: 验证邮箱
- `validMobile(mobile)`: 验证手机号
- `isExternal(path)`: 判断是否为外部链接

### 页面标题处理
**路径**: `src/utils/get-page-title.js`

**导出内容**:
- `getPageTitle(pageTitle)`: 获取页面标题

## 关键依赖与配置

### 依赖项
- **axios**: HTTP 请求库
- **js-cookie**: Cookie 操作库
- **Element UI**: UI 组件库（用于消息提示）

### 配置项
- **Token Key**: 'vue-admin-template-token'
- **Base URL**: 通过环境变量配置
- **Timeout**: 5000ms

## 数据模型

### 用户认证
```javascript
{
  token: string,           // 认证令牌
  username: string,        // 用户名
  password: string         // 密码
}
```

### 请求响应
```javascript
{
  code: number,            // 状态码
  data: any,              // 响应数据
  message: string          // 响应消息
}
```

### 验证规则
```javascript
{
  username: /^[a-zA-Z0-9_-]{4,16}$/,  // 用户名正则
  email: /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/,  // 邮箱正则
  mobile: /^1[3-9]\d{9}$/,  // 手机号正则
  url: /^(https?:\/\/)?([\da-z.-]+)\.([a-z.]{2,6})([/\w .-]*)*\/?$/  // URL 正则
}
```

## 测试与质量

### 当前测试覆盖
- ✅ `validate.spec.js` - 验证函数测试
- ✅ `param2Obj.spec.js` - 参数转换测试
- ✅ `parseTime.spec.js` - 时间解析测试
- ✅ `formatTime.spec.js` - 时间格式化测试

### 测试内容
1. **验证函数测试**
   - 用户名验证
   - 邮箱验证
   - URL 验证
   - 外部链接判断

2. **参数处理测试**
   - URL 参数解析
   - 对象转参数
   - 复杂参数处理

3. **时间处理测试**
   - 时间戳解析
   - 时间格式化
   - 时区处理

## 常见问题 (FAQ)

### Q: 如何添加新的工具函数？
A: 在 `src/utils/index.js` 中添加新的函数，并导出供其他模块使用。

### Q: 如何修改 Token 存储方式？
A: 修改 `src/utils/auth.js` 中的 `getToken`、`setToken`、`removeToken` 函数。

### Q: 如何添加新的验证规则？
A: 在 `src/utils/validate.js` 中添加新的验证函数。

### Q: 如何处理请求超时？
A: 修改 `src/utils/request.js` 中的 `timeout` 配置。

### Q: 如何添加请求拦截器？
A: 在 `src/utils/request.js` 中的 `service.interceptors.request.use` 中添加。

## 相关文件清单

### 核心文件
- `/src/utils/index.js` - 工具函数导出
- `/src/utils/auth.js` - 认证工具
- `/src/utils/request.js` - HTTP 请求工具
- `/src/utils/validate.js` - 数据验证工具
- `/src/utils/get-page-title.js` - 页面标题处理

### 测试文件
- `/tests/unit/utils/validate.spec.js` - 验证函数测试
- `/tests/unit/utils/param2Obj.spec.js` - 参数转换测试
- `/tests/unit/utils/parseTime.spec.js` - 时间解析测试
- `/tests/unit/utils/formatTime.spec.js` - 时间格式化测试

## 开发指南

### 工具函数开发规范
1. **单一职责**: 每个函数只负责一个功能
2. **纯函数**: 避免副作用，相同输入总是返回相同输出
3. **错误处理**: 提供合适的错误处理机制
4. **文档**: 添加 JSDoc 注释

### 新增工具函数步骤
1. 在对应的工具文件中添加函数
2. 编写 JSDoc 注释
3. 添加必要的错误处理
4. 编写单元测试
5. 在 `index.js` 中导出（如果需要）

### 工具函数示例
```javascript
/**
 * 格式化时间
 * @param {number|string|Date} time 时间
 * @param {string} [format='{y}-{m}-{d} {h}:{i}:{s}'] 格式
 * @returns {string} 格式化后的时间字符串
 */
export function formatTime(time, format) {
  // 实现逻辑
}
```

### 测试用例编写
```javascript
describe('Utils:formatTime', () => {
  it('should format timestamp correctly', () => {
    const timestamp = 1609459200000 // 2021-01-01 00:00:00
    const formatted = formatTime(timestamp, '{y}-{m}-{d}')
    expect(formatted).toBe('2021-01-01')
  })
})
```

## 示例代码

### 工具函数导出
```javascript
// src/utils/index.js
/**
 * Parse the time to string
 * @param {(Object|string|number)} time
 * @param {string} cFormat
 * @returns {string | null}
 */
export function parseTime(time, cFormat) {
  if (arguments.length === 0 || !time) {
    return null
  }
  const format = cFormat || '{y}-{m}-{d} {h}:{i}:{s}'
  let date
  if (typeof time === 'object') {
    date = time
  } else {
    if ((typeof time === 'string')) {
      if ((/^[0-9]+$/.test(time))) {
        time = parseInt(time)
      } else {
        time = time.replace(new RegExp(/-/gm), '/')
      }
    }
    if ((typeof time === 'number') && (time.toString().length === 10)) {
      time = time * 1000
    }
    date = new Date(time)
  }
  const formatObj = {
    y: date.getFullYear(),
    m: date.getMonth() + 1,
    d: date.getDate(),
    h: date.getHours(),
    i: date.getMinutes(),
    s: date.getSeconds(),
    a: date.getDay()
  }
  const time_str = format.replace(/{([ymdhisa])+}/g, (result, key) => {
    const value = formatObj[key]
    if (key === 'a') { return ['日', '一', '二', '三', '四', '五', '六'][value - 1] }
    return value.toString().padStart(2, '0')
  })
  return time_str
}

/**
 * @param {number} time
 * @param {string} option
 * @returns {string}
 */
export function formatTime(time, option) {
  if (('' + time).length === 10) {
    time = parseInt(time) * 1000
  } else {
    time = +time
  }
  const d = new Date(time)
  const now = Date.now()
  const diff = (now - d) / 1000
  if (diff < 30) {
    return '刚刚'
  } else if (diff < 3600) {
    return Math.ceil(diff / 60) + '分钟前'
  } else if (diff < 3600 * 24) {
    return Math.ceil(diff / 3600) + '小时前'
  } else if (diff < 3600 * 24 * 2) {
    return '1天前'
  }
  if (option) {
    return parseTime(time, option)
  } else {
    return d.getMonth() + 1 + '月' + d.getDate() + '日' + d.getHours() + '时' + d.getMinutes() + '分'
  }
}
```

### 认证工具实现
```javascript
// src/utils/auth.js
import Cookies from 'js-cookie'

const TokenKey = 'vue-admin-template-token'

export function getToken() {
  return Cookies.get(TokenKey)
}

export function setToken(token) {
  return Cookies.set(TokenKey, token)
}

export function removeToken() {
  return Cookies.remove(TokenKey)
}
```

### 验证工具实现
```javascript
// src/utils/validate.js
/**
 * @param {string} str
 * @returns {Boolean}
 */
export function validUsername(str) {
  const valid_map = ['admin', 'editor']
  return valid_map.indexOf(str.trim()) >= 0
}

/**
 * @param {string} url
 * @returns {Boolean}
 */
export function validURL(url) {
  const reg = /^(https?|ftp):\/\/([a-zA-Z0-9.-]+(:[a-zA-Z0-9.&%$-]+)*@)*((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9][0-9]?)(\.(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])){3}|([a-zA-Z0-9-]+\.)*[a-zA-Z0-9-]+\.(com|edu|gov|int|mil|net|org|biz|arpa|info|name|pro|aero|coop|museum|[a-zA-Z]{2}))(:[0-9]+)*(\/($|[a-zA-Z0-9.,?'\\+&%$#=~_-]+))*$/
  return reg.test(url)
}

/**
 * @param {string} str
 * @returns {Boolean}
 */
export function validEmail(email) {
  const reg = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/
  return reg.test(email)
}

/**
 * @param {string} str
 * @returns {Boolean}
 */
export function isExternal(path) {
  return /^(https?:|mailto:|tel:)/.test(path)
}
```