# 示例：改码任务派发

用户：把登录页的验证码改成 60 秒倒计时，并补测试。

主会话判断：涉及 2 个文件 + 跑测试，两问自检不过 → 派 1 个 `general-purpose` 子Agent。

派发 prompt：

```text
任务：登录页验证码改为 60 秒倒计时，并补单元测试
背景：当前验证码按钮点击后直接发送，无倒计时
改动范围：
- D:\Projects\demo\src\pages\Login.tsx
- D:\Projects\demo\src\pages\Login.test.tsx
接口契约：无新增导出，仅改组件内部状态
验收命令：npm test -- Login
期望输出：exit code 0，>=4 passed，无新增 warning
落盘路径：上述两个文件
打回条件：测试未通过、改了范围外文件、缺少倒计时用例 → 不合格
约束：不要改无关代码；不要提交 git
```

子Agent 返回：两个文件已改，`npm test -- Login` 输出 4 passed。

主会话复核：Read 两个文件 → 确认只改了倒计时逻辑与测试 → 实跑 `npm test -- Login` 输出 4 passed → 报完成。

回复示例：

🟢 已完成：登录页 60 秒倒计时 + 4 条测试全绿
📝 改动 2 个文件，`Login.tsx` 加倒计时状态，`Login.test.tsx` 补 3 条用例
👉 下一步：无；需要我顺手把注册页也改成同样逻辑就说一声
