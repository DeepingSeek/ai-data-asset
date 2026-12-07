---
title: 文本转语音快速开始
slug: speech-text-to-speech-quickstart
category: 专用 AI 服务 > 语音、翻译与语言 > 语音服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech
read_scope: 正文已读
---

用 Python 和 Speech SDK 把输入的文字合成为语音，并通过默认扬声器播放。运行需要 Azure Speech 资源、密钥、终结点和 Python 环境。

## 前置条件

| 项 | 要求 | 备注 |
| --- | --- | --- |
| Azure 订阅与 Speech 资源 | 必需 | 创建资源并取得密钥与终结点的步骤见[凭据与端点说明](https://docs.lunalight.top/article/service-credentials-endpoints) |
| 音频输出设备 | 必需 | 示例使用默认扬声器播放，计算机需要有可用的默认音频输出设备 |
| Python 与 SDK | 必需 | Python 版本要求以[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech)为准 |

## 设置环境变量

示例读取两个环境变量：`SPEECH_KEY` 保存资源密钥，`ENDPOINT` 保存资源终结点，形如 `https://<资源名>.cognitiveservices.azure.com`。与[语音转文字快速开始](https://docs.lunalight.top/article/speech-to-text-quickstart)使用相同的变量名。不要把密钥写进代码。

Windows（命令提示符）：

```console
setx SPEECH_KEY your-key
setx ENDPOINT your-endpoint
```

Linux 与 macOS（Bash）：

```bash
export SPEECH_KEY=your-key
export ENDPOINT=your-endpoint
```

`setx` 写入的变量在新打开的终端中生效，已打开的终端需要重新打开。`export` 只对当前终端生效。

## 安装 SDK

```console
pip install azure-cognitiveservices-speech
```

## 最小示例

将代码保存为 `speech_synthesis.py`，在设置了环境变量的终端中运行 `python speech_synthesis.py`。示例使用 `en-US-Ava:DragonHDLatestNeural` 合成输入文本；可用语音见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech)。

```python
import os
import azure.cognitiveservices.speech as speechsdk

# This example requires environment variables named "SPEECH_KEY" and "ENDPOINT"
# Replace with your own subscription key and endpoint, the endpoint is like : "https://YourResourceName.cognitiveservices.azure.com"
speech_config = speechsdk.SpeechConfig(subscription=os.environ.get('SPEECH_KEY'), endpoint=os.environ.get('ENDPOINT'))
audio_config = speechsdk.audio.AudioOutputConfig(use_default_speaker=True)

# The neural multilingual voice can speak different languages based on the input text.
speech_config.speech_synthesis_voice_name='en-US-Ava:DragonHDLatestNeural'

speech_synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config, audio_config=audio_config)

# Get text from the console and synthesize to the default speaker.
print("Enter some text that you want to speak >")
text = input()

speech_synthesis_result = speech_synthesizer.speak_text_async(text).get()

if speech_synthesis_result.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
    print("Speech synthesized for text [{}]".format(text))
elif speech_synthesis_result.reason == speechsdk.ResultReason.Canceled:
    cancellation_details = speech_synthesis_result.cancellation_details
    print("Speech synthesis canceled: {}".format(cancellation_details.reason))
    if cancellation_details.reason == speechsdk.CancellationReason.Error:
        if cancellation_details.error_details:
            print("Error details: {}".format(cancellation_details.error_details))
            print("Did you set the speech resource key and endpoint values?")
```

## 预期输出

程序先显示 `Enter some text that you want to speak >` 并等待输入。输入文字并按 Enter 后，默认扬声器播放合成的语音。

- 合成成功时，终端显示 `Speech synthesized for text [输入的文字]`。
- 合成被取消时，终端显示 `Speech synthesis canceled:` 及取消原因。原因为错误时，还会显示 `Error details:` 和 `Did you set the speech resource key and endpoint values?`。

示例不把音频保存为文件，音频只通过默认扬声器输出。

## 排错

| 问题 | 检查点 |
| --- | --- |
| 输出 `Did you set the speech resource key and endpoint values?` | `SPEECH_KEY` 与 `ENDPOINT` 是否已设置，且在运行程序的终端中生效 |
| 认证失败或找不到资源 | `SPEECH_KEY` 与 `ENDPOINT` 是否来自同一个 Speech 资源 |
| 听不到声音 | 默认音频输出设备是否可用。示例不写文件，音频只输出到默认扬声器 |
| 导入 `speechsdk` 失败 | 是否已执行 `pip install azure-cognitiveservices-speech` |

## 清理

不再使用时，删除 Speech 资源，或删除其所在的资源组。删除资源组会同时删除组内的其他资源，操作前先确认这些资源不再使用。官方页面给出了门户与命令行两种删除方式。

## 限制

- 示例每次运行合成一段在命令行输入的文字，并使用默认扬声器输出，不生成音频文件。
- 语音名称、可用语音与区域以官方页面为准。
- 其他编程语言的示例见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech)。

## 相关页面

- [语音转文字快速开始](https://docs.lunalight.top/article/speech-to-text-quickstart)：语音识别的 Python 示例，使用相同的环境变量。
- [语音服务概览](https://docs.lunalight.top/article/speech-overview)：语音服务的能力范围与资源概述。

## 参考来源

- [文本转语音快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech)：Python 代码、环境变量、安装命令与删除方式的来源。
