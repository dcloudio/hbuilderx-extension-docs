# CLI uni-app / uni-app x 运行 - 小程序@launch-miniProgram

> 需HBuilderX 5.0+ 版本

> 您也可以通过 npm 包使用此功能：[@dcloudio/hbuilderx-cli](https://www.npmjs.com/package/@dcloudio/hbuilderx-cli)

通过 CLI 将 **uni-app** 或 **uni-app x** 项目运行到各平台小程序。**uni-app** 项目支持更多小程序平台；**uni-app x** 项目目前仅支持微信小程序（`mp-weixin`）。其余平台命令标注为「仅适用于 uni-app」。完整平台对照见 [CLI 概述](/cli/README?id=project-platform)。[HBuilderX CLI](/cli/README?id=cli)

> 运行状态查询见 [运行状态查询](/cli/launch-app?id=launch-status)。

## 运行模式说明@launch-ui

> 需 HBuilderX **5.11+** 版本

`--ui` 用于切换运行方式：默认纯 CLI 运行；传 `--ui true` 时与点击 HBuilderX 工具栏「运行」按钮效果相同。详见 [运行 - 手机或模拟器](/cli/launch-app?id=launch-ui)。

## 命令说明

### launch mp-weixin@launch-mp-weixin

运行到小程序-微信（uni-app / uni-app x）

**用法：**

```shell
./cli launch mp-weixin --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-weixin` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |
| --runtime-log       | 回显运行时日志，取值：true 或 false，默认值为 false             |

**使用示例：**

```shell
# 运行到微信小程序
./cli launch mp-weixin --project 项目名称

# 运行到微信小程序（界面运行）
./cli launch mp-weixin --project 项目名称 --ui true

# 运行到微信小程序（编译模式）
./cli launch mp-weixin --project 项目名称 --compile true

# 运行到微信小程序（回显运行时日志）
./cli launch mp-weixin --project 项目名称 --runtime-log true

# 运行到微信小程序（编译错误后继续运行）
./cli launch mp-weixin --project 项目名称 --continue-on-error true

# 运行到微信小程序（组合参数：编译模式 + 回显运行时日志）
./cli launch mp-weixin --project 项目名称 --compile true --runtime-log true

# 运行到微信小程序（使用自定义脚本）
./cli launch mp-weixin --project 项目名称 --customId custom-weixin
```

### launch mp-alipay@launch-mp-alipay

运行到小程序-支付宝(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-alipay --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-alipay` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |
| --runtime-log       | 回显运行时日志，取值：true 或 false，默认值为 false             |

**使用示例：**

```shell
# 运行到支付宝小程序
./cli launch mp-alipay --project 项目名称

# 运行到支付宝小程序（编译模式）
./cli launch mp-alipay --project 项目名称 --compile true

# 运行到支付宝小程序（回显运行时日志）
./cli launch mp-alipay --project 项目名称 --runtime-log true

# 运行到支付宝小程序（编译错误后继续运行）
./cli launch mp-alipay --project 项目名称 --continue-on-error true

# 运行到支付宝小程序（组合参数：编译模式 + 回显运行时日志）
./cli launch mp-alipay --project 项目名称 --compile true --runtime-log true
```

### launch mp-baidu@launch-mp-baidu

运行到小程序-百度(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-baidu --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-baidu` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |
| --runtime-log       | 回显运行时日志，取值：true 或 false，默认值为 false             |

**使用示例：**

```shell
# 运行到百度小程序
./cli launch mp-baidu --project 项目名称

# 运行到百度小程序（编译模式）
./cli launch mp-baidu --project 项目名称 --compile true

# 运行到百度小程序（回显运行时日志）
./cli launch mp-baidu --project 项目名称 --runtime-log true

# 运行到百度小程序（编译错误后继续运行）
./cli launch mp-baidu --project 项目名称 --continue-on-error true

# 运行到百度小程序（组合参数：编译模式 + 回显运行时日志）
./cli launch mp-baidu --project 项目名称 --compile true --runtime-log true
```

### launch mp-toutiao@launch-mp-toutiao

运行到小程序-抖音(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-toutiao --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-toutiao` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |
| --runtime-log       | 回显运行时日志，取值：true 或 false，默认值为 false             |

**使用示例：**

```shell
# 运行到抖音小程序
./cli launch mp-toutiao --project 项目名称

# 运行到抖音小程序（编译模式）
./cli launch mp-toutiao --project 项目名称 --compile true

# 运行到抖音小程序（回显运行时日志）
./cli launch mp-toutiao --project 项目名称 --runtime-log true

# 运行到抖音小程序（编译错误后继续运行）
./cli launch mp-toutiao --project 项目名称 --continue-on-error true

# 运行到抖音小程序（组合参数：编译模式 + 回显运行时日志）
./cli launch mp-toutiao --project 项目名称 --compile true --runtime-log true
```

### launch mp-qq@launch-mp-qq

运行到小程序-QQ(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-qq --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-qq` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到QQ小程序
./cli launch mp-qq --project 项目名称

# 运行到QQ小程序（编译模式）
./cli launch mp-qq --project 项目名称 --compile true

# 运行到QQ小程序（编译错误后继续运行）
./cli launch mp-qq --project 项目名称 --continue-on-error true

# 运行到QQ小程序（组合参数：编译模式 + 编译错误后继续运行）
./cli launch mp-qq --project 项目名称 --compile true --continue-on-error true
```

### launch mp-360@launch-mp-360

运行到小程序-360(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-360 --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到360小程序
./cli launch mp-360 --project 项目名称

# 运行到360小程序（编译模式）
./cli launch mp-360 --project 项目名称 --compile true

# 运行到360小程序（编译错误后继续运行）
./cli launch mp-360 --project 项目名称 --continue-on-error true

# 运行到360小程序（组合参数：编译模式 + 编译错误后继续运行）
./cli launch mp-360 --project 项目名称 --compile true --continue-on-error true
```

### launch mp-jd@launch-mp-jd

运行到小程序-京东(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-jd --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-jd` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到京东小程序
./cli launch mp-jd --project 项目名称

# 运行到京东小程序（编译模式）
./cli launch mp-jd --project 项目名称 --compile true

# 运行到京东小程序（编译错误后继续运行）
./cli launch mp-jd --project 项目名称 --continue-on-error true

# 运行到京东小程序（组合参数：编译模式 + 编译错误后继续运行）
./cli launch mp-jd --project 项目名称 --compile true --continue-on-error true
```

### launch mp-kuaishou@launch-mp-kuaishou

运行到小程序-快手(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-kuaishou --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-kuaishou` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到快手小程序
./cli launch mp-kuaishou --project 项目名称

# 运行到快手小程序（编译模式）
./cli launch mp-kuaishou --project 项目名称 --compile true

# 运行到快手小程序（编译错误后继续运行）
./cli launch mp-kuaishou --project 项目名称 --continue-on-error true

# 运行到快手小程序（组合参数：编译模式 + 编译错误后继续运行）
./cli launch mp-kuaishou --project 项目名称 --compile true --continue-on-error true
```

### launch mp-lark@launch-mp-lark

运行到小程序-飞书(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-lark --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `mp-lark` |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到飞书小程序
./cli launch mp-lark --project 项目名称

# 运行到飞书小程序（编译模式）
./cli launch mp-lark --project 项目名称 --compile true

# 运行到飞书小程序（编译错误后继续运行）
./cli launch mp-lark --project 项目名称 --continue-on-error true

# 运行到飞书小程序（组合参数：编译模式 + 编译错误后继续运行）
./cli launch mp-lark --project 项目名称 --compile true --continue-on-error true
```

### launch mp-xhs@launch-mp-xhs

运行到小程序-小红书(仅适用于 uni-app)

**用法：**

```shell
./cli launch mp-xhs --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到小红书小程序
./cli launch mp-xhs --project 项目名称

# 运行到小红书小程序（编译模式）
./cli launch mp-xhs --project 项目名称 --compile true

# 运行到小红书小程序（编译错误后继续运行）
./cli launch mp-xhs --project 项目名称 --continue-on-error true

# 运行到小红书小程序（组合参数：编译模式 + 编译错误后继续运行）
./cli launch mp-xhs --project 项目名称 --compile true --continue-on-error true
```

### launch mp-harmony@launch-mp-harmony

运行到鸿蒙元服务(仅适用于 uni-app)

**用法：**

```shell
cli launch mp-harmony --help
```

**参数：**

| 参数名称            | 描述                                                                         |
| ------------------- | ---------------------------------------------------------------------------- |
| --help              | cli 命令帮助                                                                 |
| --project           | HBuilder X 里导入的项目绝对路径或目录名                                      |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --deviceId          | 指定要使用的设备序列号，默认使用第一个设备，可通过 devices list 获取设备列表 |
| --cleanCache        | 清理构建缓存，取值：true 或 false，默认值为 false                            |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false              |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false                      |

**使用示例：**

```shell
# 运行到鸿蒙元服务
cli launch mp-harmony --project 项目名称

# 运行到鸿蒙元服务（界面运行）
cli launch mp-harmony --project 项目名称 --ui true

# 运行到鸿蒙元服务（指定设备）
cli launch mp-harmony --project 项目名称 --deviceId 设备序列号

# 运行到鸿蒙元服务（清理构建缓存）
cli launch mp-harmony --project 项目名称 --cleanCache true

# 运行到鸿蒙元服务（编译模式运行）
cli launch mp-harmony --project 项目名称 --compile true

# 运行到鸿蒙元服务（编译错误后继续运行）
cli launch mp-harmony --project 项目名称 --continue-on-error true

# 运行到鸿蒙元服务（组合参数：指定设备 + 清理构建缓存）
cli launch mp-harmony --project 项目名称 --deviceId 设备序列号 --cleanCache true

# 运行到鸿蒙元服务（组合参数：编译模式 + 清理构建缓存）
cli launch mp-harmony --project 项目名称 --compile true --cleanCache true
```

### launch quickapp-webview-huawei@launch-quickapp-webview-huawei

运行到快应用-华为(仅适用于 uni-app)

**用法：**

```shell
./cli launch quickapp-webview-huawei --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到华为快应用
./cli launch quickapp-webview-huawei --project 项目名称

# 运行到华为快应用（编译模式）
./cli launch quickapp-webview-huawei --project 项目名称 --compile true

# 运行到华为快应用（编译错误后继续运行）
./cli launch quickapp-webview-huawei --project 项目名称 --continue-on-error true

# 运行到华为快应用（组合参数：编译模式 + 编译错误后继续运行）
./cli launch quickapp-webview-huawei --project 项目名称 --compile true --continue-on-error true
```

### launch quickapp-webview-union@launch-quickapp-webview-union

运行到快应用-联盟(仅适用于 uni-app)

**用法：**

```shell
./cli launch quickapp-webview-union --help
```

**参数：**

| 参数名称            | 描述                                                            |
| ------------------- | --------------------------------------------------------------- |
| --help              | cli 命令帮助                                                    |
| --project           | HBuilder X 里导入的项目名称或绝对路径                           |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --compile           | 编译模式运行（只编译代码），取值：true 或 false，默认值为 false |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false         |

**使用示例：**

```shell
# 运行到快应用联盟
./cli launch quickapp-webview-union --project 项目名称

# 运行到快应用联盟（编译模式）
./cli launch quickapp-webview-union --project 项目名称 --compile true

# 运行到快应用联盟（编译错误后继续运行）
./cli launch quickapp-webview-union --project 项目名称 --continue-on-error true

# 运行到快应用联盟（组合参数：编译模式 + 编译错误后继续运行）
./cli launch quickapp-webview-union --project 项目名称 --compile true --continue-on-error true
```

## 停止小程序运行@launch-stop-miniProgram

> 需 HBuilderX **5.41+** 版本

停止项目在指定小程序平台的运行实例。该命令可以停止由 CLI 启动的实例，也可以停止由 HBuilderX 界面启动的实例。

**用法：**

```shell
./cli launch stop <platform> --project 项目绝对路径 [过滤参数]
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --project | HBuilderX 中已导入项目的绝对路径，必填 |
| --deviceId | 可选。仅停止指定设备上的实例；仅 `mp-harmony` 支持 |

**平台命令与过滤参数：**

| 命令 | 可选过滤参数 |
| --- | --- |
| `cli launch stop mp-weixin` | 无 |
| `cli launch stop mp-alipay` | 无 |
| `cli launch stop mp-baidu` | 无 |
| `cli launch stop mp-toutiao` | 无 |
| `cli launch stop mp-qq` | 无 |
| `cli launch stop mp-360` | 无 |
| `cli launch stop mp-jd` | 无 |
| `cli launch stop mp-kuaishou` | 无 |
| `cli launch stop mp-lark` | 无 |
| `cli launch stop mp-xhs` | 无 |
| `cli launch stop mp-harmony` | `--deviceId` |
| `cli launch stop quickapp-webview-huawei` | 无 |
| `cli launch stop quickapp-webview-union` | 无 |

**使用示例：**

```shell
# 停止微信小程序运行实例
./cli launch stop mp-weixin --project D:/projects/demo-app

# 只停止指定鸿蒙设备上的元服务
./cli launch stop mp-harmony --project D:/projects/demo-app --deviceId 设备序列号
```

> 不传 `--deviceId` 时，会停止该项目在该小程序平台下匹配到的全部实例。

## 预校验开发者工具路径@launch-devtools-check

预校验小程序开发者工具路径是否可用。命令只读取运行配置和自动探测结果，不写回配置。

**用法：**

```shell
./cli launch devtools-check --platform mp-weixin
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --platform | 小程序运行平台，必填。可选值：`mp-weixin`、`mp-alipay`、`mp-baidu`、`mp-toutiao`、`mp-qq`、`mp-360`、`mp-kuaishou`、`mp-lark`、`mp-jd`、`mp-xhs`、`quickapp-webview-huawei`、`quickapp-webview-union` |

命令固定输出单行 JSON。路径可用时返回 `succ: true` 和解析到的工具路径；不可用时返回 `succ: false` 和提示信息。

```json
{"succ":true,"platform":"mp-weixin","settingKey":"weApp.devTools.path","path":"..."}
```

## 通过npm scripts使用CLI@npm

我们需要在项目中安装 [@dcloudio/hbuilderx-cli](https://www.npmjs.com/package/@dcloudio/hbuilderx-cli),它是一个桥梁，让我们可以通过命令行来调用 HBuilderX 的强大功能（如启动测试流程）。

#### 添加 npm 脚本支持

```shell
# 首先，请确保你的项目根目录下有 package.json 文件。如果没有，可以通过以下命令快速生成：
npm init -y

# 然后，安装 hbuilderx-cli 作为开发依赖：
npm install @dcloudio/hbuilderx-cli --save-dev
```

#### 使用npm命令运行小程序

```shell
# 运行到微信小程序
npm run launch:mp-weixin

# 运行到支付宝小程序
npm run launch:mp-alipay

# 运行到百度小程序
npm run launch:mp-baidu

# 运行到抖音小程序
npm run launch:mp-toutiao

# 运行到QQ小程序
npm run launch:mp-qq

# 运行到微信小程序（编译模式）
npm run launch:mp-weixin -- --compile true

# 运行到微信小程序（回显运行时日志）
npm run launch:mp-weixin -- --runtime-log true
```
