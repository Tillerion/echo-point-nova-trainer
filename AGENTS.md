# Echo Point Nova Trainer 项目规则

- 项目已获准使用 Git，GitHub 仓库按用户要求为公有；二进制发布使用带版本号 Git tag 与 GitHub Release，附 EXE 和校验文件，先核对最终产物。
- 接手按需检索 [MEMORY.md](MEMORY.md) 的问题/版本/测试入口；恢复未完成工作先读 [PROGRESS.md](PROGRESS.md)，核对当前差异。重要项目根因、有效方案及失败路线自动更新项目记忆，进展和未验证项更新进度。
- 保持 README、`.gitignore` 与实际结构一致；不提交 `.local/`、`work/`、`outputs/`、`dist/` 中的个人资料、存档、凭据或生成文件。
- 游戏版本与内存布局强相关，不绕过文件指纹或对象身份检查。只在适配版本的本地单人环境验证；写入与恢复均核对对象归属和身份。
- 底层回归入口为 `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\test.ps1`；修复可复发逻辑在现有 `tests/` 中补用例，修改内存读写/还原等相关功能后自动运行。正式回归测试保留，只清理临时生成物。
- `scripts/test.ps1 -Live` 会连接实际游戏并写入参数，仅在本轮有相应实测授权、适配版本已进单人关卡且已隔离/备份存档时执行。
- 验证报告区分底层测试、真实进程参数检查、实际游戏操作和未覆盖场景；历史截图与参数读回不能代替本轮实际游玩效果。
