# 同步上游与兼容性检查

`origin/main` 是 OhMyUnityMCP 的 Unity 安装入口。`upstream/main` 跟踪 IvanMurzak/Unity-MCP。
功能开发使用 `feature/*`，上游更新使用 `sync/*`。不要用上游分支覆盖本仓库的 `main`。

## 在独立分支合并

先用 `git status` 确认没有待提交的项目改动。新克隆的仓库用 `git remote -v` 检查远端；
仅在没有 `upstream` 时执行 `git remote add upstream https://github.com/IvanMurzak/Unity-MCP.git`。

```bash
git fetch origin main
git fetch --no-tags upstream main
git log --oneline origin/main..upstream/main
```

没有新提交就不需要同步。否则用本次日期或版本替换下面的分支名后缀：

```bash
git switch -c sync/upstream-YYYYMMDD origin/main
git merge --no-ff --no-commit upstream/main
```

按功能解决冲突，用 `git add -- <文件>` 逐个暂存。用 `git ls-files -u` 确认没有未解决的冲突，
再用 `git diff --cached upstream/main` 检查本仓库相对上游的差异。尤其注意被拆分或移动的 API。

## 合入 main 前

- 保留包 ID `com.ivanmurzak.unity.mcp` 和最低版本 `2021.3`。检查材质变体、Prefab、场景、纹理、物理、Overlay 和登录接口的版本判断及对应测试。
- 运行 `dotnet test Unity-MCP-Plugin/Tests~/EngineFree/EngineFree.csproj`。在 Unity 2021.3 测试项目中加载本地包，确认依赖就绪且 Runtime、Editor 程序集均编译成功。
- 打开 **Window → AI Game Dev**，检查两个超时输入框和构建开关。运行受影响的 EditMode 测试；若改动涉及新版 API，也在对应新版 Unity 验证。
- 按[文档同步规则](../agents/documentation-sync.md)保留中文首页、其他语言入口和指向本仓库 `#main` 的安装地址。

通过后完成合并提交，执行 `git push -u origin HEAD`，向本仓库的 `main` 提交 PR。
合并时保留上游提交历史，避免 squash 或 rebase 让下次同步重复引入相同改动。
