# 参与贡献（Contributing）

欢迎向文派开源（WenPai-org）项目提交问题反馈、文档改进与代码 Pull Request。

## 反馈与讨论入口

- **缺陷报告与功能建议**：在对应仓库提交 Issue，写清复现步骤、WordPress / PHP 版本及日志截图。
- **使用求助与生态讨论**：前往 [赛博论坛文派板块](https://meta.cyberforums.com/) 发帖交流；使用文档查阅 [WPCY 文档中心](https://wpcy.com/document)。
- **安全漏洞**：请勿公开提 Issue，参照各仓库根目录的 `SECURITY.md` 私下报告。

## 分支与 Pull Request 规范

1. 从 `main` 切出清晰命名的特性或修复分支（如 `fix/slug-sanitize`、`feat/block-preview`），不要直接向受保护的 `main` 分支强推。
2. 保持单次 PR 聚焦一个明确问题，避免夹带无关格式化或大范围重构。
3. **禁止手动修改第三方或内置分发目录**：不要直接编辑 `vendor/`、`lib/wenpai-admin-ui/` 或自动生成的构建产物；公共后台界面改进请直接向 [wenpai-admin-ui](https://feicode.com/WenPai-org/wenpai-admin-ui) 提交 PR。
4. 涉及界面与交互改动时，先查阅 [WenPai Admin UI 设计规范](https://feicode.com/WenPai-org/wenpai-admin-ui/src/branch/main/DESIGN.md)（前端画布密集型插件同时参考仓库根目录 `DESIGN.md`）。

## 本地检查与测试

提交 PR 前，请在对应插件目录运行仓库自带检查脚本（按仓库实际提供的工具执行）：

```bash
# 统一质量校验（存在 scripts/gate.sh 时）
bash scripts/gate.sh verify-all

# PHP 语法与代码规范（按仓库配置）
composer test
composer lint
```

确保在开启 `WP_DEBUG` 与 `WP_DEBUG_LOG` 的纯净 WordPress 环境中无 PHP Warning/Notice 及浏览器控制台报错，新增或修改的数据库逻辑兼容 MySQL 8.4、MariaDB 11.4 与 SQLite（WordPress Playground）。

## 国际化与文档

- 插件源字符串保持统一规范，新增用户可见文案后同步更新 `languages/*.pot` 与简体中文语言包。
- 公开仓库 `docs/` 目录仅保留面向用户与开发者的公开文档，不要提交个人临时笔记、调试凭据或私有环境配置。

## 开源许可

提交的代码默认遵循目标仓库根目录 `LICENSE` 文件声明的开源协议（通常为 GPL-2.0-or-later 或 GPL-3.0-or-later）。
