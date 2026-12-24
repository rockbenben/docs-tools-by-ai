> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# 从音视频生成双语字幕

## 先转写，再翻译

1. 在 Windows 下载 [FunASR Subtitle 发行包](https://github.com/rockbenben/funasr-subtitle/releases/latest)。CPU 包适合初次试用，CUDA 完整包需全部分卷后按说明合并；首次下载对应模型，之后可离线转写。
2. 拖入一个短音视频，运行文件转写。语言默认自动；热词、行宽和标点按素材调整。
3. 核对漏字、人名、时间轴，导出 SRT；也可导出 VTT、TXT、JSON。先导出再退出服务。
4. 将 SRT 拖进[字幕翻译器](https://tools.newzone.top/zh/subtitle-translator)，设置目标语言和双语输出。详见[字幕翻译指南](/guide/translation/subtitle-translator/index.md)。
5. 用播放器检查时间轴及双语顺序。YouTube Studio 上传 UTF-8 SRT；软字幕样式需要选支持的格式和播放器。

## 区分文件与实时转写

实时麦克风/电脑声音识别需要独立的 Paraformer 中文实时模型；电脑声音需选择有音轨的共享来源。实时模式不区分说话人，时间按收音块估算；对时间轴精度有要求时用文件转写。实时模式和文件转写不能同时跑。

FunASR 在本机转写；如果选择云端翻译引擎，待译字幕文本会发给所选服务。
