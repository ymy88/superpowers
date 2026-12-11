# CLAUDE.md

## `personal` 分支：每次改动插件内容都要升版本号

`personal` 分支是 ymy88 的 fork，本机通过 marketplace `superpowers-ymy88`（指向 `ymy88/superpowers` 的 `personal` 分支）安装成插件 `superpowers@superpowers-ymy88`。

`claude plugin update` 只比较版本号，不比较提交。版本号不变，它就回复“已是最新版本”，新改动装不上来。

所以只要改动会进到插件里（skills、hooks、agents、commands、插件清单等），在推送到 `origin/personal` 之前，必须把版本号往上加一档：

- 格式：`<上游版本>-ymy.<N>`，只加 `N`，例如 `X.Y.Z-ymy.4` → `X.Y.Z-ymy.5`。
- 用脚本统一改，不要手改：`scripts/bump-version.sh <新版本号>`。版本号出现在 12 个文件里（清单见 `.version-bump.json`），只改 `.claude-plugin/` 下的两个文件会让其他 harness 的清单和 Claude Code 的不一致。
- 脚本依赖 `jq` 和 `yq`（改 `.hermes-plugin/plugin.yaml` 用的）。`yq` 必须用 `brew install yq` 安装，那是 Go 写的 mikefarah/yq，脚本用的 `strenv()`、`-i` 等写法只有它支持；不要用 `pip install yq`，pip 装的是另一个同名的 Python 包装器，语法不兼容。
- 改完跑 `scripts/bump-version.sh --check`，确认所有文件一致。
- 版本号改动可以和代码改动放进同一个提交，也可以单独提交；但推送出去的 `personal` 分支上，最后一个改了插件内容的提交之后，版本号必须已经升过。

只改仓库里不进插件的东西（`tests/`、`docs/`、本文件）时，不用升版本号。
