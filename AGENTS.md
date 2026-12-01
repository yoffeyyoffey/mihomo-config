# mihomo-config 开发与学习规范

本项目既是个人网络分流配置工程（Configuration as Code），也是**《计算机网络》课程的活教材**（详见 `ROADMAP.md`）。

## 1. 安全红线（最高优先级）
1. **严禁触碰 `local/`**：绝对不要读取、打印、引用、分析或提交 `local/` 下的任何文件（包含真实 VPS IP、UUID、密码）。
2. **只基于脱敏模板工作**：一切原理讲解、规则演练、脚本测试与文档修改，一律只使用 `templates/` 下的脱敏配置（如 `templates/mobile.example.yaml`）。
3. **提交前核查**：每次 `git commit` 前确认 `git status` 中不存在 `local/`、`*.local.yaml`、`secrets.*` 或 `.env`。

## 2. 学习模式约定（Phase 2 吃透原理）
- 讲解 `dns`（DoH / `fake-ip` / `fake-ip-filter`）、`sniffer`、`proxies`、`rules` 时，主动对应到《计算机网络》协议栈（应用层 DNS → TLS SNI 嗅探 → 网络层路由匹配 → 传输层转发）。
- 遵循全局 `course-coach` 习惯：演练分流规则时先让用户预测匹配结果再核对；学完一个模块由用户自己写 3 句话总结，批改后再追加记录到 `NOTES.md`。
