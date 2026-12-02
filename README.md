# Superseded preview

社区版已迁移到 [Topology Dispatch](https://github.com/heartInsert/topology-dispatch)。请从新仓库获取通用版本。

The community release has moved to [Topology Dispatch](https://github.com/heartInsert/topology-dispatch).

## Archived preview documentation

一个只读 Orca 侧栏插件，用本地调度快照查看主机槽、横向执行 DAG 和待派队列。

A read-only Orca sidebar for host capacity, a left-to-right execution DAG, and a dispatch queue. The current interface is in Simplified Chinese. The bundled demo uses synthetic data, and the panel also reads snapshots you select from your computer.

![横向执行图，已展开 Windows 验收节点的详情](media/dag.png)

## 安装与使用

需要 Orca 1.4.246 或更新版本。可在 Orca 的插件设置从 GitHub 仓库 `heartInsert/jingxin-dispatch-panel` 安装，或在 Orca 社区目录搜索「净心派单台」。安装时 Orca 会请求运行沙箱面板的同意。

- **现在在跑**查看 Mac 和 Windows 槽位、释放条件以及 Cloud 并行任务。
- **单卡执行图**从左到右显示依赖。点选节点后，图下方显示该节点的证据、阻塞原因及链接。窄侧栏支持图内左右滚动。
- **接下来派什么**按快照提供的顺序显示候选及阻塞，保留认领、受理和回执未知等状态。

启动时显示合成示例。选择「打开本地快照…」可导入自己的 [v1 快照](DATA.md)。导入仅在当前面板内存中使用。插件声明零额外 Orca 权限。快照中的外部链接由点击触发，经 Orca 打开。

## 开发验证

```sh
orca plugin validate . --json
node --test test/model.test.mjs
```

浏览器回放使用系统已有的 Chromium 和 Playwright Core。脚本在测试结束时关闭本地 HTTP 服务和浏览器进程。

```sh
npm install --no-save --no-package-lock playwright-core
PANEL_CHROME_PATH='/path/to/chromium' node test/replay.mjs
```

本版本经过浏览器回放和 Orca 清单检查。隔离桌面宿主中的原生加载尚待验证。

## 许可证

[MIT](LICENSE)
