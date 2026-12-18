# Contributing / 贡献规范

Keep changes focused. Read the repository's existing development instructions
and preserve its build, test, formatting, and license requirements. Run the
checks relevant to the changed behavior and document any checks not performed.
Use synthetic or explicitly public fixtures, and keep both language versions
in sync when changing bilingual documentation.

提交保持单一目的，遵守现有开发、测试、格式和许可要求；记录实际执行的相关检查。
测试使用合成或明确公开的数据，双语文档同步更新。

Do not commit credentials, environment files, customer materials, personal
contact data, machine-specific user paths, recordings, runtime databases,
or agent/session logs. Use placeholder-only configuration examples.
Report security or privacy issues privately as described in SECURITY.md.

不得提交凭据、环境文件、客户材料、个人联系方式、用户目录、录音、运行数据库或会话日志。
配置示例仅使用占位符，安全及隐私问题按照 SECURITY.md 私密反馈。

## Fork scope / Fork 范围

This fork tracks [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo). This policy applies to changes maintained in this fork; upstream code retains its original license and contribution process.

本规范仅补充此 fork 的维护流程，不变更上游版权、许可或贡献约定。
