[根目录](../CLAUDE.md) > **tests**

# Tests 模块文档

## 变更记录 (Changelog)

- **2025-09-26 14:36**: 初始化 Tests 模块文档

## 模块职责

Tests 模块负责项目的测试工作，包含单元测试、集成测试和端到端测试。该模块使用 Jest 作为测试框架，确保代码质量和功能的正确性。

## 入口与启动

### 测试配置
- **Jest 配置**: `jest.config.js`
- **测试目录**: `tests/unit/`
- **测试覆盖**: `src/utils/` 和 `src/components/` 目录

### 测试结构
```
tests/
├── unit/                   # 单元测试
│   ├── components/         # 组件测试
│   │   ├── Breadcrumb.spec.js
│   │   ├── Hamburger.spec.js
│   │   └── SvgIcon.spec.js
│   └── utils/              # 工具函数测试
│       ├── formatTime.spec.js
│       ├── param2Obj.spec.js
│       ├── parseTime.spec.js
│       └── validate.spec.js
└── unit/coverage/          # 测试覆盖率报告
```

## 对外接口

### 测试命令
```bash
# 运行单元测试
npm run test:unit

# 运行CI测试（包含代码检查）
npm run test:ci
```

### 测试配置
**路径**: `jest.config.js`

**配置项**:
- **moduleFileExtensions**: 支持的文件扩展名
- **transform**: 文件转换配置
- **moduleNameMapper**: 模块名映射
- **testMatch**: 测试文件匹配模式
- **collectCoverageFrom**: 覆盖率收集配置

## 关键依赖与配置

### 依赖项
- **Jest**: 测试框架
- **Vue Test Utils**: Vue 测试工具
- **Babel**: JavaScript 编译器
- **Vue CLI**: Vue 脚手架工具

### 测试环境
- **Node.js**: 运行环境
- **jsdom**: 浏览器环境模拟
- **Vue Test Utils**: Vue 组件测试工具

## 测试覆盖情况

### 当前覆盖范围
- ✅ **Utils 模块**: validate.js, param2Obj.js, parseTime.js, formatTime.js
- ✅ **Components 模块**: Breadcrumb, Hamburger, SvgIcon
- ❌ **API 模块**: user.js, table.js
- ❌ **Store 模块**: app.js, settings.js, user.js
- ❌ **Views 模块**: 各页面组件

### 覆盖率配置
```javascript
collectCoverageFrom: [
  'src/utils/**/*.{js,vue}',
  '!src/utils/auth.js',
  '!src/utils/request.js',
  'src/components/**/*.{js,vue}'
],
coverageDirectory: '<rootDir>/tests/unit/coverage',
coverageReporters: ['lcov', 'text-summary']
```

## 测试与质量

### 测试类型
1. **单元测试**
   - 工具函数测试
   - 组件渲染测试
   - 计算属性测试

2. **集成测试**
   - 组件交互测试
   - 状态管理测试
   - 路由测试

3. **端到端测试**
   - 用户流程测试
   - 完整功能测试

### 测试最佳实践
1. **测试命名**: 使用 `*.spec.js` 或 `*.test.js` 后缀
2. **测试结构**: 遵循 AAA 模式（Arrange, Act, Assert）
3. **断言使用**: 使用 Jest 提供的断言方法
4. **Mock 处理**: 合理使用 Mock 减少外部依赖

## 常见问题 (FAQ)

### Q: 如何运行测试？
A: 使用 `npm run test:unit` 命令运行所有测试，或使用 `npm run test:ci` 运行 CI 测试。

### Q: 如何生成测试覆盖率报告？
A: 测试运行后会自动生成覆盖率报告，位于 `tests/unit/coverage/` 目录。

### Q: 如何测试 Vue 组件？
A: 使用 Vue Test Utils 提供的 `mount` 或 `shallowMount` 方法挂载组件。

### Q: 如何测试异步代码？
A: 使用 `async/await` 或返回 Promise 的方式处理异步代码。

### Q: 如何排除某些文件不被测试覆盖？
A: 在 `collectCoverageFrom` 配置中使用 `!` 前缀排除文件。

## 相关文件清单

### 配置文件
- `/jest.config.js` - Jest 配置文件
- `/babel.config.js` - Babel 配置文件
- `/package.json` - 项目配置和脚本

### 测试文件
- `/tests/unit/components/Breadcrumb.spec.js` - 面包屑组件测试
- `/tests/unit/components/Hamburger.spec.js` - 汉堡菜单组件测试
- `/tests/unit/components/SvgIcon.spec.js` - SVG 图标组件测试
- `/tests/unit/utils/validate.spec.js` - 验证函数测试
- `/tests/unit/utils/param2Obj.spec.js` - 参数转换测试
- `/tests/unit/utils/parseTime.spec.js` - 时间解析测试
- `/tests/unit/utils/formatTime.spec.js` - 时间格式化测试

### 覆盖率报告
- `/tests/unit/coverage/` - 测试覆盖率报告目录

## 开发指南

### 测试文件编写规范
1. **文件命名**: 与被测试文件同名，添加 `.spec.js` 后缀
2. **测试分组**: 使用 `describe` 分组相关测试
3. **测试用例**: 使用 `it` 或 `test` 定义单个测试
4. **断言**: 使用 `expect` 进行断言
5. **清理**: 使用 `beforeEach` 和 `afterEach` 进行测试前后的清理

### 组件测试模板
```javascript
import { mount } from '@vue/test-utils'
import ComponentName from '@/components/ComponentName'

describe('ComponentName', () => {
  let wrapper

  beforeEach(() => {
    wrapper = mount(ComponentName, {
      propsData: {
        // props 配置
      }
    })
  })

  afterEach(() => {
    wrapper.destroy()
  })

  it('renders correctly', () => {
    expect(wrapper.exists()).toBe(true)
  })

  it('emits events correctly', async () => {
    await wrapper.find('.button').trigger('click')
    expect(wrapper.emitted().eventName).toBeTruthy()
  })
})
```

### 工具函数测试模板
```javascript
import { functionName } from '@/utils/utils'

describe('Utils:functionName', () => {
  it('should return correct result', () => {
    const input = 'test'
    const expected = 'expected result'
    const result = functionName(input)
    expect(result).toBe(expected)
  })

  it('should handle edge cases', () => {
    expect(functionName(null)).toBe('')
    expect(functionName(undefined)).toBe('')
    expect(functionName('')).toBe('')
  })
})
```

### Mock 使用示例
```javascript
import axios from 'axios'
jest.mock('axios')

describe('API Tests', () => {
  it('should handle successful response', async () => {
    const mockData = { data: 'test' }
    axios.get.mockResolvedValue({ data: mockData })

    const result = await fetchData()
    expect(result).toEqual(mockData)
  })

  it('should handle error response', async () => {
    const mockError = new Error('Network error')
    axios.get.mockRejectedValue(mockError)

    await expect(fetchData()).rejects.toThrow('Network error')
  })
})
```

## 示例代码

### 组件测试示例
```javascript
import { mount } from '@vue/test-utils'
import Hamburger from '@/components/Hamburger/index.vue'

describe('Hamburger', () => {
  let wrapper

  beforeEach(() => {
    wrapper = mount(Hamburger, {
      propsData: {
        isActive: false
      }
    })
  })

  afterEach(() => {
    wrapper.destroy()
  })

  it('renders correctly', () => {
    expect(wrapper.find('.hamburger').exists()).toBe(true)
  })

  it('toggles active state when clicked', async () => {
    await wrapper.trigger('click')
    expect(wrapper.emitted().toggleClick).toBeTruthy()
  })

  it('applies correct class based on isActive prop', () => {
    expect(wrapper.find('.hamburger').classes()).not.toContain('is-active')

    wrapper.setProps({ isActive: true })
    expect(wrapper.find('.hamburger').classes()).toContain('is-active')
  })
})
```

### 工具函数测试示例
```javascript
import { validUsername, isExternal } from '@/utils/validate.js'

describe('Utils:validate', () => {
  describe('validUsername', () => {
    it('should return true for valid usernames', () => {
      expect(validUsername('admin')).toBe(true)
      expect(validUsername('editor')).toBe(true)
    })

    it('should return false for invalid usernames', () => {
      expect(validUsername('xxxx')).toBe(false)
      expect(validUsername('')).toBe(false)
      expect(validUsername(null)).toBe(false)
    })
  })

  describe('isExternal', () => {
    it('should return true for external links', () => {
      expect(isExternal('https://github.com')).toBe(true)
      expect(isExternal('http://github.com')).toBe(true)
      expect(isExternal('mailto:test@example.com')).toBe(true)
      expect(isExternal('tel:1234567890')).toBe(true)
    })

    it('should return false for internal links', () => {
      expect(isExternal('/dashboard')).toBe(false)
      expect(isExternal('./dashboard')).toBe(false)
      expect(isExternal('dashboard')).toBe(false)
      expect(isExternal('github.com')).toBe(false)
    })
  })
})
```

### 异步测试示例
```javascript
import { login } from '@/api/user'

describe('API:user', () => {
  beforeEach(() => {
    // Mock axios 请求
    jest.spyOn(axios, 'post').mockResolvedValue({
      data: {
        code: 20000,
        data: {
          token: 'test-token'
        }
      }
    })
  })

  it('should login successfully', async () => {
    const loginData = {
      username: 'admin',
      password: '123456'
    }

    const result = await login(loginData)
    expect(result.code).toBe(20000)
    expect(result.data.token).toBe('test-token')
  })

  it('should handle login error', async () => {
    jest.spyOn(axios, 'post').mockRejectedValue(new Error('Login failed'))

    await expect(login({})).rejects.toThrow('Login failed')
  })
})
```

### 覆盖率报告说明
测试覆盖率报告包含以下指标：
- **Statements**: 语句覆盖率
- **Branches**: 分支覆盖率
- **Functions**: 函数覆盖率
- **Lines**: 行覆盖率

报告文件位于 `tests/unit/coverage/lcov-report/index.html`，可以在浏览器中查看详细结果。