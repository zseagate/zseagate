# zseagate profile 仓库维护约定

## sync_repos.py 自动同步

- `scripts/sync_repos.py`：拉 GitHub API → 更新 README.md 的 AUTO-SYNC 段（全部仓库列表）+ INDEX 段（分类索引）；
- **Actions 每日自动同步已停用**（省额度）：workflow 已删掉 `schedule`，只保留 `workflow_dispatch`，需要在 Actions 页面手动 Run workflow，或本地跑 `python3 scripts/sync_repos.py`；分类只认 `repos_meta.json`，直接改 README 会在下次刷新时被覆盖；
- 元数据 `scripts/repos_meta.json`：手工维护分类（categories）+ 中文描述（descriptions）；
- **每次跑完 sync_repos.py 后，检查 INDEX 段是否有"🆕 新仓库（待归类）"**：
  - 有 → 判断每个新仓库该归哪个分类，更新 repos_meta.json 的 categories + descriptions，重跑脚本，提交推送；
  - 无 → 完成。
- **仓库改名时**（如 free-api-gateway → new-api-gateway）：脚本找不到旧名会落入"新仓库待归类"，需在 repos_meta.json 里改名 + 归类；
- **推送冲突**（Actions 自动提交抢先）：`git pull --rebase` → 若 Actions 版本已含同步结果则 `git rebase --skip`，否则解决冲突后重跑脚本；
- **归档仓库**（GitHub 上 archived=true）会被脚本自动跳过，不出现在仓库列表和项目索引里；归档前在 repos_meta.json 里一并删掉它的 categories/descriptions 条目即可（不删也不会报错，只是留垃圾）；
- 提交用 `-c user.name=zseagate -c user.email=zseagate@users.noreply.github.com`。
