# miniprogram-ui-test

微信小程序 UI 自动化测试 Skill，用于 Claude Code。

## 安装方法

### 方法一：手动安装

将 `miniprogram-ui-test.md` 文件复制到你的 Claude Code skills 目录：

```bash
cp miniprogram-ui-test.md ~/.claude/skills/
```

### 方法二：直接下载

```bash
curl -o ~/.claude/skills/miniprogram-ui-test.md https://raw.githubusercontent.com/chaceli/miniprogram-ui-test-skill/main/miniprogram-ui-test.md
```

## 功能特性

- ✅ 自动启动小程序
- ✅ 点击测试 - 验证元素是否可点击
- ✅ 响应测试 - 点击后页面数据是否变化
- ✅ 布局验证 - 元素位置和尺寸是否正确
- ✅ 输入测试 - 表单输入功能验证
- ✅ 安全区域测试 - 鸿蒙兼容性检测
- ✅ 生成测试报告（含JSON）

## 使用方法

在 Claude Code 中，当你需要测试小程序UI时：

```
帮我测试小程序的UI
```

Claude 会自动调用这个 skill 进行测试。

## 前提条件

1. 安装依赖：
```bash
npm install --save-dev miniprogram-automator
```

2. 开启开发者工具服务端口：
   - 微信开发者工具 → 设置 → 安全设置 → 开启服务端口

## 项目结构

```
project/
├── e2e/
│   ├── ui-test.js      # 测试脚本
│   └── screenshots/    # 截图目录
├── utils/
│   └── safe-area.js    # 安全区域工具（鸿蒙兼容）
└── package.json
```

## License

Apache License 2.0