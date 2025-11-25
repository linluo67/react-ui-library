# 贡献指南

感谢您对 React UI Library 的关注！我们欢迎任何形式的贡献，包括但不限于：

- 🐛 Bug 报告
- 💡 功能建议
- 📖 文档改进
- 💻 代码贡献
- 🎨 设计改进

## 📋 开发准备

### 环境要求
- Node.js 14+ 
- npm 6+ 或 yarn 1.22+
- Git

### 本地开发设置

1. **Fork 仓库**
   ```bash
   # 在 GitHub 上点击 Fork 按钮
   ```

2. **克隆你的 fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/react-ui-library.git
   cd react-ui-library
   ```

3. **安装依赖**
   ```bash
   npm install
   ```

4. **启动开发服务器**
   ```bash
   npm start  # 启动 Storybook
   ```

5. **运行测试**
   ```bash
   npm test        # 运行测试
   npm run test:coverage  # 运行测试并生成覆盖率报告
   ```

## 🔄 开发流程

### 1. 创建分支
```bash
git checkout -b feature/your-feature-name
# 或
git checkout -b fix/issue-number
```

### 2. 分支命名规范
- `feature/` - 新功能
- `fix/` - Bug 修复
- `docs/` - 文档更新
- `style/` - 样式/UI 改进
- `refactor/` - 代码重构
- `test/` - 测试相关

### 3. 代码规范
- 使用 TypeScript 编写代码
- 遵循项目的 ESLint 和 Prettier 配置
- 为新功能编写测试
- 更新相关文档

### 4. 提交规范
我们使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```bash
git commit -m "feat: add new Button component"
git commit -m "fix: resolve modal overlay issue"
git commit -m "docs: update installation guide"
```

提交类型：
- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动

### 5. Pull Request

1. **推送分支**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **创建 PR**
   - 在 GitHub 上创建 Pull Request
   - 使用清晰的标题和描述
   - 关联相关的 Issue（如果有）

3. **PR 模板**
   ```markdown
   ## 🎯 变更描述
   简要描述本次变更的内容

   ## 🔗 相关 Issue
   Closes #123

   ## 📝 变更类型
   - [ ] 新功能
   - [ ] Bug 修复
   - [ ] 文档更新
   - [ ] 样式改进
   - [ ] 重构
   - [ ] 测试

   ## ✅ 检查清单
   - [ ] 代码已通过 lint 检查
   - [ ] 所有测试已通过
   - [ ] 已添加/更新测试
   - [ ] 已更新文档
   - [ ] 已测试在不同浏览器的兼容性
   ```

## 🧪 测试指南

### 单元测试
- 使用 Jest 和 React Testing Library
- 测试组件的行为，而不是实现细节
- 确保测试覆盖率 > 80%

### 测试示例
```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('should render button with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button')).toHaveTextContent('Click me');
  });

  it('should call onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

## 📚 文档规范

### 组件文档
每个组件应该包含：
- 组件描述和用途
- Props 说明
- 使用示例
- Storybook stories

### JSDoc 注释
```tsx
/**
 * Button component for user interactions
 * @param variant - Button style variant
 * @param size - Button size
 * @param disabled - Whether the button is disabled
 * @param onClick - Click handler function
 */
export interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  onClick?: () => void;
}
```

## 🎨 设计指南

### 设计原则
- **一致性** - 保持组件间的视觉和交互一致性
- **可访问性** - 遵循 WCAG 2.1 AA 标准
- **响应式** - 适配不同屏幕尺寸
- **主题化** - 支持深色模式和自定义主题

### CSS/样式规范
- 使用 CSS-in-JS (styled-components)
- 支持主题系统
- 使用语义化的 CSS 类名
- 确保可访问性

## 🚀 发布流程

我们使用语义化版本 (Semantic Versioning)：
- `MAJOR` - 破坏性变更
- `MINOR` - 新功能（向后兼容）
- `PATCH` - Bug 修复

发布由维护者负责，通过 GitHub Actions 自动化完成。

## 🤝 社区准则

### 行为准则
- 保持友好和专业
- 尊重不同观点
- 提供建设性反馈
- 帮助新贡献者

### 沟通渠道
- GitHub Issues - Bug 报告和功能请求
- GitHub Discussions - 一般讨论和问答
- Discord - 实时讨论（开发中）

## ❓ 获取帮助

如果您在贡献过程中遇到问题：
1. 查看现有的 Issues 和 Discussions
2. 搜索文档
3. 在 GitHub 上创建新的 Issue
4. 联系维护者：linluo67@example.com

## 🙏 致谢

感谢所有为 React UI Library 做出贡献的开发者！您的每一份贡献都让这个项目变得更好。

---

再次感谢您的贡献！🎉
