# M5 本机草稿流程

先运行 `doctor` 核对本地 11.6.0 的精确 profile。官方 build 13281 / `a490d9a0…`
使用 [计划格式](plan-format.md) 中的基础视频和普通字幕示例。高级项和 `ui-export` 仅适用于
`1748fa32…`。两者不自动转码，build 不互用；13281 另接受下述 FlowState 原片格式。

以下 `SKILL` 和 `WORK` 替换为绝对路径，输出使用本次不存在的新目录。

```bash
python3 SKILL/scripts/headless_draft.py build --plan WORK/plan.json --out WORK/build
python3 SKILL/scripts/headless_draft.py verify-build --build WORK/build
python3 SKILL/scripts/headless_draft.py publish --build WORK/build --audit WORK/publish-audit
python3 SKILL/scripts/headless_draft.py verify --build WORK/build --report WORK/after-cold-reopen.json
```

`build` 只写隔离目录；`publish` 仅在任务授权且剪映正常退出时登记本机首页。
`verify` 只读核对当前库的 `185→189` 保存回读、镜像、素材与计划节点。
可见性须保持 true；透明度与计划静态值或关键帧一致。只有计划内的字体、资源与关键帧可接受。

实际播放、保存退出和冷重开是独立验收；导出见 [UI 导出](export-macos.md)，
编辑原有基础草稿见 [编辑副本](edit-existing-macos.md)。
部分资源保存后绑定到经过字节校验的原生缓存；保留本机缓存，不能承诺草稿完全独立迁移。

## 13281 FlowState 原片输入

该精确 profile 可新建引用 4096×3072、30000/1001 fps、8-bit HEVC（yuv420p 或 yuvj420p）、内嵌 AAC 的视频段，以及独立 AAC 混音轨。原片逐字节复制，不按码率转码；源尺寸和帧率独立于输出画布。已实测 240 Mbps 原片打开、用户播放和剪映 UI 短样导出。该新增范围仅适用于新建；既有 edit 和 ui-export 命令范围不扩大。每个正式工程仍需实测画面、声音和导出。
