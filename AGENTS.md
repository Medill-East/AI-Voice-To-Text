<!-- director:wire BEGIN -->
- Director 看板接线〔本项目；此节由 Director 看板维护，勿手改〕
    - 恢复/接手项目时用 ProjectInfo/ProjectProgress.md 定位；局部修改按需读相关代码与说明
    - 收工后：进展变化时更新 ProjectInfo/ProjectProgress.md（覆盖写现状快照）；有决策则追加 ProjectInfo/roadmap.md
    - 留痕：按全局规范在回合/工作段结束记录；按可恢复工作段 Git 备份，不逐次工具调用提交
    - 全项目规矩：见用户级 AGENTS.md / CLAUDE.md 内 Director 治理节
<!-- director:wire END -->

# Project Instructions

- Prefer small, reviewable diffs and keep changes consistent with the existing Electron + TypeScript architecture.
- Add or update tests for behavior changes.
- Before editing, state the files to change and a short implementation plan.
- Every user-visible release must bump `package.json` and `package-lock.json` version before build/push; otherwise in-app update checks and GitHub Release tags may not surface the new build.
- After pushing a change that publishes a GitHub Release, run `npm run release:cleanup` locally so `release/` only keeps the current macOS DMG and `release/mac-arm64/V2T.app`.
