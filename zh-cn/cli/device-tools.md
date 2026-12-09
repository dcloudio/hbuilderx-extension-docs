# App 安装与 IPA 签名@device-tools

通过 CLI 向 Android / iOS 设备安装安装包，或对 IPA 文件进行签名。

## install apk@install-apk

安装 APK 到指定 Android 设备。

**用法：**

```shell
./cli install apk --help
./cli install apk --file D:/packages/demo.apk --deviceId 设备序列号
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --file | APK 文件路径，必填 |
| --deviceId | 目标设备 ID，必填。可通过 [获取设备列表](/cli/devices-list) 查询 |

## install ipa@install-ipa

安装 IPA 到指定 iOS 设备。

**用法：**

```shell
./cli install ipa --help
./cli install ipa --file /Users/demo/packages/demo.ipa --deviceId 设备序列号
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --file | IPA 文件路径，必填 |
| --deviceId | 目标设备 ID，必填。可通过 [获取设备列表](/cli/devices-list) 查询 |

## sign ipa@sign-ipa

使用 p12 证书和 mobileprovision 描述文件对 IPA 重新签名。

**用法：**

```shell
./cli sign ipa --help
./cli sign ipa \
  --source /path/to/base.ipa \
  --cert /path/to/cert.p12 \
  --password 证书密码 \
  --symbol /path/to/profile.mobileprovision \
  --package com.example.app \
  --output /path/to/base-signed.ipa \
  --json true
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --source | 待签名的 IPA 文件路径，必填 |
| --cert | iOS p12 证书文件路径，必填 |
| --symbol | iOS 签名描述文件路径（`mobileprovision`），必填 |
| --package | iOS Bundle ID，必填 |
| --output | 签名后 IPA 的输出路径，必填 |
| --password | p12 证书密码；证书有密码时填写 |
| --json | 是否只输出最终 JSON 结果，取值：`true` 或 `false`，默认值为 `false` |

> 签名前请确认 Bundle ID、p12 证书、证书密码和描述文件相互匹配。
