# CLI 申请 AppID@appid

> 需 HBuilderX **5.41+** 版本

通过 CLI 为项目申请 DCloud AppID，并写入项目 `manifest.json` 的 `appid` 节点。

## appid apply@appid-apply

以项目名称作为应用名称申请 AppID。申请前请先登录 DCloud 账号，并确保项目已导入 HBuilderX。

**用法：**

```shell
./cli appid apply --help
./cli appid apply --project D:/projects/demo-app
./cli appid apply --project D:/projects/demo-app --json true
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --project | HBuilderX 中已导入项目的绝对路径，必填 |
| --json | 是否以 JSON 格式输出，取值：`true` 或 `false`，默认值为 `false` |

**JSON 输出示例：**

```json
{
  "success": true,
  "project": "demo-app",
  "path": "D:/projects/demo-app",
  "appid": "__UNI__XXXXXXX"
}
```

> 账号未登录、项目未导入或申请失败时不会修改 `manifest.json`。如果项目中已有 AppID，请先确认是否需要重新申请。
