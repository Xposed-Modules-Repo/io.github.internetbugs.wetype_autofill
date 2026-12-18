# 微信输入法自动填充

WeType-Autofill 把密码管理器提供的账号建议放进微信输入法的候选栏。点一下账号，Android 就会把用户名和密码填入登录表单。

<p>
  <img src="https://raw.githubusercontent.com/InternetBugs/WeType-Autofill/v1.2/docs/screenshots/light.png" width="46%" alt="浅色键盘的候选栏显示两个账号">
  <img src="https://raw.githubusercontent.com/InternetBugs/WeType-Autofill/v1.2/docs/screenshots/dark.png" width="46%" alt="深色键盘的候选栏显示首个账号和全部账号按钮">
</p>

## 安装与启用

需要 Android 11 或更高版本、LSPosed 和支持 Android 内联自动填充的密码管理器。

1. [下载并安装 APK](https://github.com/Xposed-Modules-Repo/io.github.internetbugs.wetype_autofill/releases/latest)，在 LSPosed 中启用「微信输入法自动填充」。
2. 勾选 **系统框架** 和 **微信输入法**（`com.tencent.wetype`）两个作用域，重启设备。
3. 在系统设置中搜索「自动填充」，选择密码管理器，再把微信输入法设为当前键盘。
4. 打开已保存账号的应用，点一下登录框，在候选栏选择账号。

## 使用提示

- 有 1 到 2 个账号时，直接点选即可。候选栏放不下时可左右滑动。
- 有 3 个及以上账号时，点「全部账号」展开列表。输入拼音时，候选栏会切回中文选词。
- 选用微信输入法时，系统框架会维持与自动填充服务的连接。密码库仍按你设置的时间上锁。
- 同时启用 [WeType UI Enhanced](https://modules.lsposed.org/module/com.xposed.wetypehook/) 时，账号面板会跟随键盘的背景和圆角设置。

密码管理器负责匹配账号，Android 负责填入表单。模块展示系统提供的建议视图，不读取或保存密码。

截图来自 Android 15 模拟器，使用微信输入法 4.0.2、LSPosed 2.2.2 和本地测试服务。第三方密码管理器与主题在真机上的效果仍待验证。

[源码与完整说明](https://github.com/InternetBugs/WeType-Autofill) · [反馈问题](https://github.com/InternetBugs/WeType-Autofill/issues)
