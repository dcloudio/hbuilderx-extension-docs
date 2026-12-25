# CLI uni-app / uni-app x 运行 - WEB@launch-web

> 需HBuilderX 5.0+ 版本

> 您也可以通过 npm 包使用此功能：[@dcloudio/hbuilderx-cli](https://www.npmjs.com/package/@dcloudio/hbuilderx-cli)

通过 CLI 将 **uni-app** 或 **uni-app x** 项目运行到 Web 或手机 H5。[HBuilderX CLI](/cli/README?id=cli)

> **适用项目**：uni-app、uni-app x（`web`）。完整平台对照见 [CLI 概述](/cli/README?id=project-platform)。

> 运行状态查询见 [运行状态查询](/cli/launch-app?id=launch-status)。

## 运行模式说明@launch-ui

> 需 HBuilderX **5.11+** 版本

`--ui` 用于切换运行方式：默认纯 CLI 运行；传 `--ui true` 时与点击 HBuilderX 工具栏「运行」按钮效果相同。详见 [运行 - 手机或模拟器](/cli/launch-app?id=launch-ui)。

## 命令说明

### launch web

运行到 Web 或手机 H5

**用法：**

```shell
./cli launch web --help
```

**参数：**

| 参数名称            | 描述                                                                       |
| ------------------- | -------------------------------------------------------------------------- |
| --help              | cli 命令帮助                                                               |
| --project           | HBuilder X 里导入的项目名称或绝对路径                                      |
| --customId          | 自定义脚本 ID（需 HBuilderX 5.41+），对应项目 `package.json` 中 `uni-app.scripts` 的 key；脚本平台需为 `web`（uni-app x）或 `h5`（uni-app）；未传入 `--browser` 时使用脚本中的 `browser` 配置 |
| --ui                | 切换为界面运行模式（需 HBuilderX 5.11+）。默认纯 CLI 运行，传 `--ui true` 后通过界面启动。取值：true 或 false，默认值为 false |
| --browser           | 浏览器类型，取值：Built、Chrome、Firefox、Ie、Edge、Safari，默认值为 Built |
| --continue-on-error | 编译错误后继续运行，取值：true 或 false，默认值为 false                    |
| --pagePath          | 启动页面路径                                                               |
| --pageQuery         | 启动页面查询参数，多个参数使用 & 连接                                      |

**使用示例：**

```shell
# 运行到Web（使用默认浏览器）
./cli launch web --project 项目名称

# 运行到Web（界面运行）
./cli launch web --project 项目名称 --ui true

# 运行到Web（指定Chrome浏览器）
./cli launch web --project 项目名称 --browser Chrome

# 运行到Web（指定Firefox浏览器）
./cli launch web --project 项目名称 --browser Firefox

# 运行到Web（指定Edge浏览器）
./cli launch web --project 项目名称 --browser Edge

# 运行到Web（指定Safari浏览器）
./cli launch web --project 项目名称 --browser Safari

# 运行到Web（指定IE浏览器）
./cli launch web --project 项目名称 --browser Ie

# 运行到Web（编译错误后继续运行）
./cli launch web --project 项目名称 --continue-on-error true

# 运行到Web（使用自定义Web脚本）
./cli launch web --project 项目名称 --customId custom-web
```

> Web 端不支持仅编译模式，请勿传入 `--compile`。

## 停止 Web 运行@launch-stop-web

> 需 HBuilderX **5.41+** 版本

停止项目在 Web 平台的运行实例。该命令可以停止由 CLI 启动的实例，也可以停止由 HBuilderX 界面启动的实例。

**用法：**

```shell
./cli launch stop web --project 项目绝对路径 [过滤参数]
```

**参数：**

| 参数名称 | 描述 |
| --- | --- |
| --help | 查看 CLI 命令帮助 |
| --project | HBuilderX 中已导入项目的绝对路径，必填 |
| --browser | 可选。仅停止指定浏览器中的实例，取值：`Chrome` 或 `Built` |

**使用示例：**

```shell
# 停止 Web 项目的全部运行实例
./cli launch stop web --project D:/projects/demo-app

# 只停止 Chrome 中的运行实例
./cli launch stop web --project D:/projects/demo-app --browser Chrome
```

> 不传 `--browser` 时，会停止该项目在 Web 平台下匹配到的全部实例。

## 通过npm scripts使用CLI@npm

我们需要在项目中安装 [@dcloudio/hbuilderx-cli](https://www.npmjs.com/package/@dcloudio/hbuilderx-cli),它是一个桥梁，让我们可以通过命令行来调用 HBuilderX 的强大功能（如启动测试流程）。

#### 添加 npm 脚本支持

```shell
# 首先，请确保你的项目根目录下有 package.json 文件。如果没有，可以通过以下命令快速生成：
npm init -y

# 然后，安装 hbuilderx-cli 作为开发依赖：
npm install @dcloudio/hbuilderx-cli --save-dev
```

#### 使用npm命令运行应用

```shell
# 运行到 Web（使用默认浏览器）
npm run launch:web

# 运行到 Web（指定Chrome浏览器）
npm run launch:web -- --browser Chrome

```
