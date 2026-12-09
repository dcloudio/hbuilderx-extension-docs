# 重启应用@restart-app

通过 CLI 重启设备上正在运行的 App。该命令常与 [uni-app x 蒸汽模式 DevTools](/cli/uniappx-vapor-devtools) 配合，用于在调试会话断开后重新拉起应用。

> **适用平台**：`app-android` / `app-ios` / `app-harmony`。

## restart app@restart-app-command

**用法：**

```shell
./cli restart app --help
./cli restart app --project D:/projects/demo-app --deviceId 设备序列号
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --project | 项目绝对路径或 HBuilderX 中已导入的项目名称，必填 |
| --deviceId | 需要重启应用的设备 ID，必填。可通过 [获取设备列表](/cli/devices-list) 查询 |
| --debug | 是否以调试模式启动，取值：`true` 或 `false`，默认值为 `false`；Android App 通过 `-D` 参数启动 |
| --devtools_info | 完整序列化的 Vapor DevTools `RuntimeInfo`，仅在本次重启期间临时注入 |

> `--devtools_info` 可能包含认证 Token，请勿写入日志、文档或持久化配置。
