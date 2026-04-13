# 小红书账号登录状态

## 忘仔馒头（test账号）

- **昵称**：忘仔馒头
- **小红书号**：4913825534
- **用户ID**：616c88f50000000002026e9d
- **手机**：18120501903
- **登录状态文件**：`wangzaimantou.json`
- **保存时间**：2026-03-15 23:26

## 使用方法

在 Playwright 中加载登录状态：

```javascript
const context = await browser.newContext({
  storageState: '/Users/aibuddy/.openclaw/workspace/skills/xiaohongshu-automation/auth/wangzaimantou.json'
});
```

或者使用 xiaohongshu-automation skill 时指定：

```bash
# 在脚本中使用
--auth-file wangzaimantou.json
```

## 状态有效期

- localStorage 中的登录信息通常有效期较长
- 如果遇到登录失效，需要重新获取并更新 wangzaimantou.json
- 建议每次使用前检查是否能正常访问 creator.xiaohongshu.com

## 其他账号

如需添加更多账号，按以下格式保存：
- `其他账号名称.json` - 对应账号

保存方式：
1. 用浏览器登录目标账号
2. 执行 storageState 导出
3. 保存为对应名称的 json 文件（使用账号昵称，不用test/prod）