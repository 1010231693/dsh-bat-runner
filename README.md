# dsh-bat-runner

<p align="center"><img src="icon.svg" width="96" height="96" alt="dsh-bat-runner"></p>

<p align="center"><b>简体中文</b> · <a href="./README.en.md"><b>English</b></a></p>

**一个可以在DSH中运行任何bat脚本的插件，终端日志直接显示在DSH主界面，可控制启停，可设置日志面板外观，可任意拖动/缩放。**

[<img src="assets/screenshot-running.png" width="70%" alt="面板实拍：脚本正在跑，终端日志逐字显示在 DSH 主界面上">](./assets/screenshot-running.png)

[<img src="assets/screenshot-empty.png" width="70%" alt="空面板：没有日志时显示两行引导">](./assets/screenshot-empty.png)

[<img src="assets/screenshot-settings.png" width="70%" alt="设置窗：运行 Bat ｜ 日志文件 ｜ 日志外观三栏；界面语言在外观栏第一个，默认跟随 DSH">](./assets/screenshot-settings.png)

## 安装

- 命令行安装（当前可用）：

  ```bash
  dsh plugin --profile web add dsh-bat-runner
  ```

- 或在 DSH 的「插件市场」搜索 **dsh-bat-runner** 安装（市场收录后可见）。

安装后请**完全退出 DSH 再启动**。

## 使用

1. 鼠标移到面板右上角，点齿轮 **⚙** 打开设置面板。
2. 面板左半部分支持打开磁盘选择bat脚本，启动运行。
3. 面板右半部分支持调整日志面板的外观、字体、特效等。

## 兼容与说明

- 仅支持 Windows（依赖 `cmd`、PowerShell 与 `taskkill`）。
- 兼容 DSH 0.2.2 及以上、0.4.0 以下（含 0.3.0 系列）；超出声明范围时 DSH 会跳过本插件，而不是让主程序崩溃。
- 面板显示脚本原样输出；编码默认按 GBK 解码，脚本里写了 `chcp 65001` 的按 UTF-8。
- 日志默认保留最近 40 行，可在插件的 bundle 配置里调整（`keepLines`）。

## 更新

- **0.4.7**：兼容适配 DSH 0.3.0，升级 DSH 后插件不再导致主程序无法启动。
- **0.4.6**：日志面板新增固定按钮：点一下固定面板位置、禁止拖动，再点一下恢复；顺带修复外边框在鼠标移出后偶发不自动消失的问题。
- **0.4.5**：修复日志面板拖到最左会跳回最右的问题，左缘可嵌入至面板一半宽后停住。

---

<p align="center"><b>简体中文</b> · <a href="./README.en.md"><b>English</b></a></p>

## License

MIT
