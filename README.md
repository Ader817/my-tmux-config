# my-tmux-config

一份简洁的 tmux 配置：开启鼠标、Vi 复制模式，窗口与窗格从 1 开始编号，关闭自动重命名；可选集成 TPM 插件（状态栏前缀高亮、会话持久化、Yank 等）。

## 需求
- Tmux >= 2.3
- 可选：TPM（Tmux Plugin Manager）

## 快速开始

仅使用基础配置（不装插件）：

1) 将仓库中的 `tmux.config` 内容拷贝到 `~/.tmux.conf`
2) 使配置生效：

```zsh
tmux source-file ~/.tmux.conf   # 在 tmux 会话中重载
# 或退出所有会话后重新启动 tmux
```

启用插件（通过 TPM）：

1) 安装 TPM
```zsh
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```
2) 启动 tmux 后按前缀键 + 大写 I 安装插件（前缀键默认为 C-b）

> 配置里已设置 `TMUX_PLUGIN_MANAGER_PATH` 并在末尾 `run '~/.tmux/plugins/tpm/tpm'`。

## 这份配置做了什么

- 窗口与窗格从 1 开始编号：`set -g base-index 1`，`set -g pane-base-index 1`
- 显示窗格编号驻留 10 秒：`display-panes-time 10000`（前缀 + q）
- 开启鼠标：点击切换、滚轮滚动、拖拽分割线调整大小
- 关闭自动/程序改名：`allow-rename off`，`automatic-rename off`
- 复制模式使用 Vi 键位：`setw -g mode-keys vi`（前缀 + [ 进入）
- 关闭窗口后自动重排编号：`renumber-windows on`
- 状态栏右侧：`#{prefix_highlight} #H | 日期时间`

提示：本配置未修改 tmux 的前缀键，保持默认 `C-b`。

## 插件列表（可选）

- `seebi/tmux-colors-solarized`：Solarized 主题
- `tmux-plugins/tmux-pain-control`：窗格移动/调大小增强
- `tmux-plugins/tmux-prefix-highlight`：前缀键/复制模式高亮
- `tmux-plugins/tmux-resurrect`：会话持久化（保存/恢复），保存目录：`~/.tmux/resurrect`
- `tmux-plugins/tmux-sensible`：一组合理默认
- `tmux-plugins/tmux-yank`：与系统剪贴板集成
- `tmux-plugins/tpm`：插件管理器

如需使用具体功能与快捷键，请查看各插件仓库文档。

## 常用操作速查

- 重载配置：
```zsh
tmux source-file ~/.tmux.conf
```
- 进入复制模式（Vi 键位）：前缀 + [
- 显示窗格编号并跳转：前缀 + q（编号显示 10 秒）

## 参考

- https://think.leftshadow.com/docs/tmux/config/