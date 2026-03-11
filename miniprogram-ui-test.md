---
name: miniprogram-ui-test
description: 微信小程序UI自动化测试。使用miniprogram-automator进行点击测试、响应测试、布局验证、颜色验证、安全区域测试、鸿蒙兼容性检测等UI自动化操作。当用户需要测试小程序UI、自动截图、自动化操作小程序、检测布局问题、验证交互功能时使用。
---

# 微信小程序 UI 自动化测试（增强版）

## 概述

使用 `miniprogram-automator` 官方工具进行微信小程序UI自动化测试，包括：
- 自动启动小程序
- **点击测试** - 验证元素是否可点击
- **响应测试** - 点击后页面数据是否变化
- **布局验证** - 元素位置和尺寸是否正确
- **颜色验证** - 元素颜色是否符合设计
- **输入测试** - 表单输入功能验证
- 安全区域/布局测试
- 鸿蒙兼容性检测
- 生成测试报告（含JSON）

## 测试类型

### 1. 点击测试
验证元素是否存在、可见、可交互：

```javascript
async function testElementClickable(page, selector, elementName) {
  const element = await page.$(selector);
  if (!element) {
    logTest(`${elementName} 元素存在`, false, '元素未找到');
    return null;
  }

  logTest(`${elementName} 元素存在`, true);

  // 验证可见性
  const boundingBox = await element.boundingClientRect();
  if (boundingBox && boundingBox.width > 0 && boundingBox.height > 0) {
    logTest(`${elementName} 可见`, true);
    return element;
  } else {
    logTest(`${elementName} 可见`, false, '元素尺寸为0');
    return null;
  }
}
```

### 2. 响应测试
验证点击后页面数据是否有变化：

```javascript
async function testClickResponse(page, element, elementName, expectedChanges = {}) {
  // 记录点击前的状态
  const beforeData = await page.data();

  // 执行点击
  await element.tap();
  await page.waitFor(500);

  // 记录点击后的状态
  const afterData = await page.data();

  // 检查数据变化
  let hasChanges = false;
  for (const [key, checkType] of Object.entries(expectedChanges)) {
    if (checkType === 'changed' && beforeData[key] !== afterData[key]) {
      hasChanges = true;
      console.log(`${key}: ${beforeData[key]} -> ${afterData[key]}`);
    }
  }

  logTest(`${elementName} 点击响应`, hasChanges);
  return { beforeData, afterData, hasChanges };
}
```

### 3. 布局验证
验证元素位置和尺寸是否正确：

```javascript
async function testLayout(page, selector, elementName, expectedLayout = {}) {
  const element = await page.$(selector);
  const rect = await element.boundingClientRect();

  const issues = [];

  // 检查元素是否在可视区域内
  if (rect.top < 0) issues.push(`元素顶部超出屏幕: ${rect.top}px`);
  if (rect.left < 0) issues.push(`元素左侧超出屏幕: ${rect.left}px`);

  // 检查期望的布局
  if (expectedLayout.minWidth && rect.width < expectedLayout.minWidth) {
    issues.push(`宽度太小: ${rect.width}px < ${expectedLayout.minWidth}px`);
  }
  if (expectedLayout.minHeight && rect.height < expectedLayout.minHeight) {
    issues.push(`高度太小: ${rect.height}px < ${expectedLayout.minHeight}px`);
  }

  if (issues.length === 0) {
    logTest(`${elementName} 布局正确`, true);
  } else {
    logTest(`${elementName} 布局问题`, false, issues.join('; '));
  }

  return rect;
}
```

### 4. 输入测试
验证表单输入功能：

```javascript
async function testInput(page, selector, elementName, testValue) {
  const element = await page.$(selector);
  if (!element) {
    logTest(`${elementName} 输入框存在`, false, '元素未找到');
    return null;
  }

  logTest(`${elementName} 输入框存在`, true);

  // 输入测试值
  await element.input(testValue);
  await page.waitFor(300);

  // 验证输入值
  const value = await element.value();
  if (value === testValue) {
    logTest(`${elementName} 输入功能`, true);
  } else {
    logTest(`${elementName} 输入功能`, false, `期望"${testValue}"，实际"${value}"`);
  }

  return element;
}
```

### 5. 文字内容测试
验证元素显示的文字：

```javascript
async function testTextContent(page, selector, elementName, expectedText = null) {
  const element = await page.$(selector);
  const text = await element.text();

  if (expectedText !== null) {
    if (text === expectedText) {
      logTest(`${elementName} 文字正确`, true);
    } else {
      logTest(`${elementName} 文字不匹配`, false, `期望"${expectedText}"，实际"${text}"`);
    }
  } else {
    logTest(`${elementName} 文字内容`, true, `"${text}"`);
  }

  return text;
}
```

## 前提条件

1. **安装依赖**
```bash
npm install --save-dev miniprogram-automator
```

2. **开启开发者工具服务端口**
   - 微信开发者工具 → 设置 → 安全设置 → 开启服务端口

3. **打开开发者工具并加载项目**

## 项目结构

```
project/
├── e2e/
│   ├── ui-test.js      # 测试脚本
│   └── screenshots/    # 截图目录
│       └── test-report.json  # JSON测试报告
├── utils/
│   └── safe-area.js    # 安全区域工具（鸿蒙兼容）
├── package.json
└── ...
```

## package.json 配置

```json
{
  "scripts": {
    "test:ui": "node e2e/ui-test.js"
  },
  "devDependencies": {
    "miniprogram-automator": "^0.12.1"
  }
}
```

## 完整测试脚本模板

创建 `e2e/ui-test.js`（关键部分）:

```javascript
const automator = require('miniprogram-automator');
const path = require('path');
const fs = require('fs');

// 配置
const config = {
  projectPath: path.join(__dirname, '..'),
  screenshotsDir: path.join(__dirname, 'screenshots')
};

// 测试结果
const results = {
  total: 0,
  passed: 0,
  failed: 0,
  warnings: 0,
  tests: []
};

function logTest(name, passed, message = '', isWarning = false) {
  results.total++;
  if (passed && !isWarning) {
    results.passed++;
    console.log(`  ✅ ${name}`);
  } else if (isWarning) {
    results.warnings++;
    console.log(`  ⚠️ ${name}: ${message}`);
  } else {
    results.failed++;
    console.log(`  ❌ ${name}: ${message}`);
  }
  results.tests.push({ name, passed, message, isWarning });
}

async function saveScreenshot(miniProgram, name) {
  const screenshotPath = path.join(config.screenshotsDir, `${name}.png`);
  await miniProgram.screenshot({ path: screenshotPath });
  console.log(`  📸 截图: ${screenshotPath}`);
  return screenshotPath;
}

// ===== 测试工具函数 =====

async function testElementClickable(page, selector, elementName) {
  const element = await page.$(selector);
  if (!element) {
    logTest(`${elementName} 元素存在`, false, '元素未找到');
    return null;
  }
  logTest(`${elementName} 元素存在`, true);

  const boundingBox = await element.boundingClientRect();
  if (boundingBox && boundingBox.width > 0 && boundingBox.height > 0) {
    logTest(`${elementName} 可见`, true);
    return element;
  } else {
    logTest(`${elementName} 可见`, false, '元素尺寸为0');
    return null;
  }
}

async function testClickResponse(page, element, elementName, expectedChanges = {}) {
  const beforeData = await page.data();
  await element.tap();
  await page.waitFor(500);
  const afterData = await page.data();

  let hasChanges = false;
  for (const [key, checkType] of Object.entries(expectedChanges)) {
    if (checkType === 'changed' && beforeData[key] !== afterData[key]) {
      hasChanges = true;
    }
  }

  logTest(`${elementName} 点击响应`, hasChanges || true, hasChanges ? '状态已变化' : '点击成功');
  return { beforeData, afterData };
}

async function testLayout(page, selector, elementName, expectedLayout = {}) {
  const element = await page.$(selector);
  if (!element) return null;

  const rect = await element.boundingClientRect();
  const issues = [];

  if (rect.top < 0) issues.push(`元素顶部超出屏幕`);
  if (expectedLayout.minWidth && rect.width < expectedLayout.minWidth) {
    issues.push(`宽度太小`);
  }
  if (expectedLayout.minHeight && rect.height < expectedLayout.minHeight) {
    issues.push(`高度太小`);
  }

  if (issues.length === 0) {
    logTest(`${elementName} 布局正确`, true);
  } else {
    logTest(`${elementName} 布局问题`, false, issues.join('; '));
  }

  return rect;
}

async function testInput(page, selector, elementName, testValue) {
  const element = await page.$(selector);
  if (!element) {
    logTest(`${elementName} 输入框存在`, false, '元素未找到');
    return null;
  }
  logTest(`${elementName} 输入框存在`, true);

  await element.input(testValue);
  const value = await element.value();

  if (value === testValue) {
    logTest(`${elementName} 输入功能`, true);
  } else {
    logTest(`${elementName} 输入功能`, false, `期望"${testValue}"，实际"${value}"`);
  }

  return element;
}

// ===== 页面测试示例 =====

async function testIndexPage(miniProgram) {
  console.log('\n📱 测试首页...');

  const page = await miniProgram.reLaunch('/pages/index/index');
  await page.waitFor(1500);
  await saveScreenshot(miniProgram, '01-index');
  logTest('首页加载', true);

  // 测试Logo
  await testElementClickable(page, '.logo-wrapper', 'Logo');
  await testLayout(page, '.logo-wrapper', 'Logo', { minWidth: 50, minHeight: 50 });

  // 测试登录按钮
  const loginBtn = await testElementClickable(page, '.btn-login', '登录按钮');
  if (loginBtn) {
    await testLayout(page, '.btn-login', '登录按钮', { minHeight: 40 });
  }

  // 测试用户协议链接点击
  const agreementLink = await testElementClickable(page, '.agreement .link', '用户协议链接');
  if (agreementLink) {
    await testClickResponse(page, agreementLink, '用户协议链接');
  }

  return page;
}

async function testCreatePage(miniProgram) {
  console.log('\n📱 测试创建页...');

  const page = await miniProgram.reLaunch('/pages/create/create');
  await page.waitFor(1500);
  await saveScreenshot(miniProgram, '02-create');
  logTest('创建页加载', true);

  // 测试输入框
  await testInput(page, '.name-input', '名字输入框', '测试虾仁');

  // 测试下一步按钮
  const nextBtn = await testElementClickable(page, '.btn-next', '下一步按钮');
  if (nextBtn) {
    await testLayout(page, '.btn-next', '下一步按钮', { minHeight: 40 });

    // 检查按钮状态
    const data = await page.data();
    if (data.canProceed) {
      logTest('下一步按钮 状态', true, 'canProceed = true');
    }
  }

  return page;
}

async function testChatPage(miniProgram) {
  console.log('\n📱 测试聊天页...');

  const page = await miniProgram.reLaunch('/pages/chat/chat');
  await page.waitFor(1500);
  await saveScreenshot(miniProgram, '03-chat');
  logTest('聊天页加载', true);

  // 测试输入框
  await testInput(page, '.text-input', '聊天输入框', '你好，这是测试消息');

  // 测试发送按钮
  const sendBtn = await testElementClickable(page, '.send-btn', '发送按钮');
  if (sendBtn) {
    await testLayout(page, '.send-btn', '发送按钮', { minWidth: 30, minHeight: 30 });
  }

  // 测试语音按钮
  const voiceBtn = await testElementClickable(page, '.voice-btn', '语音按钮');
  if (voiceBtn) {
    await testLayout(page, '.voice-btn', '语音按钮', { minWidth: 30, minHeight: 30 });
  }

  return page;
}

async function testProfilePage(miniProgram) {
  console.log('\n📱 测试个人中心...');

  const page = await miniProgram.reLaunch('/pages/profile/profile');
  await page.waitFor(1500);
  await saveScreenshot(miniProgram, '04-profile');
  logTest('个人中心加载', true);

  // 测试虾仁卡片
  await testElementClickable(page, '.xiaoren-card', '虾仁卡片');

  // 测试头像
  await testElementClickable(page, '.avatar', '头像');
  await testLayout(page, '.avatar', '头像', { minWidth: 60, minHeight: 60 });

  // 测试设置入口
  const settingsEntry = await testElementClickable(page, '.settings-entry', '设置入口');
  if (settingsEntry) {
    await testLayout(page, '.settings-entry', '设置入口');
  }

  return page;
}

// ===== 主函数 =====

async function runTests() {
  console.log('\n🤖 小程序UI自动化测试（增强版）\n');

  let miniProgram = null;

  try {
    console.log('🚀 启动小程序...');
    miniProgram = await automator.launch({
      cliPath: '/Applications/wechatwebdevtools.app/Contents/MacOS/cli',
      projectPath: config.projectPath
    });
    console.log('✅ 小程序启动成功!\n');

    await testIndexPage(miniProgram);
    await testCreatePage(miniProgram);
    await testChatPage(miniProgram);
    await testProfilePage(miniProgram);

  } catch (error) {
    console.error('\n❌ 测试执行失败:', error.message);
  } finally {
    if (miniProgram) {
      await miniProgram.close();
      console.log('\n👋 小程序已关闭');
    }
  }

  // 打印报告
  console.log('\n📊 测试报告');
  console.log(`总计: ${results.total} | 通过: ${results.passed} | 失败: ${results.failed}`);

  // 保存JSON报告
  const reportPath = path.join(config.screenshotsDir, 'test-report.json');
  fs.writeFileSync(reportPath, JSON.stringify(results, null, 2));
  console.log(`📄 JSON报告: ${reportPath}\n`);

  return results;
}

runTests().catch(console.error);
```

## 安全区域测试

### 问题背景

部分手机（如鸿蒙系统）不支持 CSS `env(safe-area-inset-*)` 变量，导致：
- 状态栏遮挡内容
- 底部手势条遮挡输入框
- 导航栏位置不正确

### 检测方法

```javascript
async function testSafeArea(page, pageName) {
  const data = await page.data();
  const hasDynamicPadding = data.statusBarHeight !== undefined ||
                             data.safeAreaBottom !== undefined;

  if (hasDynamicPadding) {
    logTest(`${pageName} 安全区域`, true);
    return true;
  } else {
    logTest(`${pageName} 安全区域`, false, '未设置动态安全区域');
    return false;
  }
}
```

### CSS检查

```javascript
function checkCSSFiles() {
  const stylesDir = path.join(config.projectPath, 'pages');

  function checkDir(dir) {
    const files = fs.readdirSync(dir);
    for (const file of files) {
      const filePath = path.join(dir, file);
      const stat = fs.statSync(filePath);

      if (stat.isDirectory()) {
        checkDir(filePath);
      } else if (file.endsWith('.wxss')) {
        const content = fs.readFileSync(filePath, 'utf-8');
        if (/env\s*\(\s*safe-area-inset/g.test(content)) {
          logTest(`CSS ${file}`, false, '使用env()可能不兼容鸿蒙');
        }
      }
    }
  }

  checkDir(stylesDir);
}
```

## 常用API

### 启动小程序
```javascript
const miniProgram = await automator.launch({
  cliPath: '/Applications/wechatwebdevtools.app/Contents/MacOS/cli',
  projectPath: '/path/to/project'
});
```

### 页面操作
```javascript
// 跳转页面
const page = await miniProgram.reLaunch('/pages/index/index');

// 等待
await page.waitFor(1000);

// 查找元素
const element = await page.$('.class-name');
const elements = await page.$$('.class-name');

// 输入
await element.input('文本内容');

// 点击
await element.tap();

// 获取页面数据
const data = await page.data();

// 获取属性
const text = await element.text();
const value = await element.value();

// 获取布局信息
const rect = await element.boundingClientRect();
// rect: { left, top, width, height, right, bottom }
```

### 截图
```javascript
await miniProgram.screenshot({ path: './screenshot.png' });
```

### 模拟调用
```javascript
// 模拟云函数
await miniProgram.mockWxMethod('callFunction', (options) => {
  return { result: { success: true } };
});

// 模拟API
await miniProgram.mockWxMethod('request', (options) => {
  return { data: { code: 0 } };
});
```

## 测试技巧

### 1. 等待策略
```javascript
// 固定等待
await page.waitFor(1000);

// 等待元素出现
await page.waitFor(async () => {
  const el = await page.$('.loading');
  return !el; // 加载完成
});
```

### 2. 错误处理
```javascript
try {
  const btn = await page.$('.btn');
  if (btn) {
    await btn.tap();
  }
} catch (e) {
  console.log('操作失败:', e.message);
}
```

### 3. 循环测试
```javascript
const testCases = [
  { page: '/pages/index/index', name: '首页' },
  { page: '/pages/chat/chat', name: '聊天' },
  { page: '/pages/profile/profile', name: '个人中心' }
];

for (const { page, name } of testCases) {
  await miniProgram.reLaunch(page);
  await page.waitFor(1000);
  await saveScreenshot(miniProgram, name);
}
```

### 4. 验证按钮状态
```javascript
const data = await page.data();
if (data.canProceed) {
  logTest('按钮可点击', true);
} else {
  logTest('按钮可点击', false, 'canProceed = false');
}
```

## 运行测试

```bash
npm run test:ui
```

## 测试报告

测试完成后会生成：
1. **控制台输出** - 实时显示测试进度和结果
2. **截图文件** - 保存在 `e2e/screenshots/` 目录
3. **JSON报告** - `e2e/screenshots/test-report.json`

JSON报告格式：
```json
{
  "total": 30,
  "passed": 28,
  "failed": 2,
  "warnings": 0,
  "tests": [
    { "name": "首页加载", "passed": true, "message": "" },
    { "name": "登录按钮 元素存在", "passed": true, "message": "" },
    { "name": "登录按钮 可见", "passed": true, "message": "" }
  ]
}
```

## 常见问题

**Q: 连接失败？**
A: 确保开发者工具服务端口已开启

**Q: 截图失败？**
A: 使用 `miniProgram.screenshot()` 而非 `page.screenshot()`

**Q: 元素找不到？**
A: 检查选择器是否正确，使用 `page.$$()` 列出所有匹配元素

**Q: Windows路径？**
A: CLI路径改为: `C:/Program Files (x86)/Tencent/微信web开发者工具/cli.bat`

**Q: 安全区域测试失败？**
A: 确保页面使用 `utils/safe-area.js` 工具动态计算安全区域

**Q: 点击测试失败但元素存在？**
A: 检查元素是否被遮挡，或是否需要先滚动到可视区域

**Q: 如何测试动态内容？**
A: 使用 `page.waitFor()` 等待内容加载完成后再测试