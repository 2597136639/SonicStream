# SonicStream

**把电脑变成手机的无线音箱。** Turn your PC into a wireless speaker for your phone — low-latency system audio streaming over Wi-Fi.

Windows 端抓取系统正在播放的声音(WASAPI loopback),经 UDP 推送到 Android 手机实时播放。适合:电脑看片声音太小想用手机当音箱、主机接不了音箱、多人同听一台电脑的音频。

[![Release v3.2](https://img.shields.io/badge/Release-v3.2-blue)](https://github.com/2597136639/SonicStream/releases/tag/v3.2)

## 特性

- **Opus 编码**:192–512 kbps 连续可调(RFC6716 规范上限),LOWDELAY 模式 + 带内 FEC,弱网丢包可无感恢复
- **PCM 无损档**:f32 比特级直传(~3 Mbps),完全等于电脑输出,大帧自动分片不超 MTU
- **低延迟**:默认缓冲下端到端实测约 95–115 ms,网络极好时可压到 70–90 ms
- **多客户端**:手机 A 用 Opus、手机 B 用无损,可同时连同一个服务端
- **免安装**:服务端是单目录绿色包,双击 bat 即启动并显示本机 IP;音质档位在手机 App 内随时切换、立即生效

## 快速开始(3 步)

1. **电脑**:从 [Releases](../../releases) 下载 `SonicStream-Server-win64.zip`,解压后双击 `启动服务端.bat`,记下窗口显示的 PC IP(手机开热点一般是 `192.168.137.1`)
2. **手机**:连同一 Wi-Fi / 热点,安装 `SonicStream.apk`
3. App 里输入 IP、端口 `8765`,点「连接」——电脑放什么,手机就响什么

> 防火墙需放行 UDP 8765 / TCP 8766(首次运行 Windows 会弹窗,点允许即可)。

## 下载

### 方式一:整包(最稳,推荐)
仓库根目录的 **`SonicStream_v3.2.zip`**(30 MB)——含 Android 客户端 + Windows 服务端 + 使用说明,解压即用。
- 在本页上方文件列表点该 zip 下载,或用 **Code → Download ZIP**(走 codeload,连通性最稳)
- 适合:同校园网等对 GitHub 附件直链(`objects.githubusercontent.com`)受限的环境

### 方式二:单文件(体积更小)
从 [Releases v3.2](../../releases/tag/v3.2) 按需下其中一个:

| 文件 | 说明 | SHA256 |
|---|---|---|
| `SonicStream.apk` | Android 客户端(6 MB) | `e8485465ef86dee8c6b6cb18219641828b76236ff06b382b2faa1eeec57b0103` |
| `SonicStream-Server-win64.zip` | Windows 服务端(Win10/11 x64,含原生依赖,**请勿删除 node_modules**) | `68d549af69e4b8d55e6516b42e5d1b67e4c2d3885895475a4ed24bcc600aa115` |

> 方式二走 GitHub 附件服务器,部分内网/校园网无法访问;下载失败请改用方式一。

下载后可用 `certutil -hashfile 文件名 SHA256` 校验,防止文件损坏或被替换。

## 音质与延迟档位(App 内切换)

| 档位 | 带宽 | 端到端延迟 | 适用 |
|---|---|---|---|
| Opus 320k(标准) | ~0.3 Mbps | ~95–115 ms | 日常推荐 |
| Opus 512k(顶格) | ~0.5 Mbps | 同上 | 追求音质 |
| PCM 无损 | ~3 Mbps | ~95–115 ms | 有线/极好 Wi-Fi |
| 缓冲调 20–35 ms | — | ~70–90 ms | 网络极好 |
| 缓冲调 80 ms+ | — | 更稳 | 干扰大的 Wi-Fi |

## 服务端命令行参数

```
SonicStreamServer.exe [选项]
  --port N          端口(默认 8765,音频 UDP N,探针 TCP N+1)
  --device N        指定采集设备(--list 查看,支持名称片段)
  --gain N          Opus 档软件增益,默认 1(PCM 无损档不受影响)
  --opus-bitrate N  默认码率 kbps(默认 128)
  --no-opus         全部客户端强制 PCM f32 直通
```

## 常见问题

- **flexaudio load failed** → `node_modules` 没有和 exe 放在同一目录,整个文件夹一起拷贝
- **声音发炸** → 旧版增益问题,v3.1 起已修;嫌响度不够再 `--gain 2`
- **连不上** → 手机必须连同一个 Wi-Fi/热点(用移动数据不行);检查防火墙 UDP 8765
- **完全无声** → 看服务端 `peak=` 是否 SILENT(电脑本身没在放声音,用 `--device` 换采集设备)

完整使用说明和私有协议文档见仓库内 [使用说明.md](使用说明.md)。

## 许可证

[MIT](LICENSE)
