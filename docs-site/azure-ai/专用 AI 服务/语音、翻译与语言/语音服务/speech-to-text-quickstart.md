---
title: 语音转文字快速开始
slug: speech-to-text-quickstart
category: 专用 AI 服务 > 语音、翻译与语言 > 语音服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions
read_scope: 正文已读
---

使用 Speech SDK 和默认麦克风，将一句英语转换为文字。运行需要 Azure Speech 资源、密钥、终结点和 Python 环境。也可以通过[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text)查看门户试用及其他语言的示例。

## 前置条件

| 项 | 要求 | 备注 |
| --- | --- | --- |
| Azure 订阅与 Speech 资源 | 必需 | 创建资源并取得密钥和终结点，步骤见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text) |
| 麦克风 | 必需 | 示例使用默认麦克风；音频文件的写法见官方快速开始 |
| Python 与 SDK | 必需 | 运行环境与运行库要求见官方快速开始 |

可用区域见[区域支持页](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions)。

## 步骤

### Python 示例

1. 设置环境变量 `SPEECH_KEY`（资源密钥）与 `ENDPOINT`（资源终结点，形如 `https://<资源名>.cognitiveservices.azure.com`）。Python 示例只读取这两个变量。
2. 安装 Speech SDK：`pip install azure-cognitiveservices-speech`。
3. 把下面的代码保存为 `speech_recognition.py` 并运行：`python speech_recognition.py`。

示例改编自官方快速开始 [Speech to text quickstart（Python）](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text)。

```python
import os
import azure.cognitiveservices.speech as speechsdk

speech_config = speechsdk.SpeechConfig(
    subscription=os.environ.get("SPEECH_KEY"),
    endpoint=os.environ.get("ENDPOINT"),
)
speech_config.speech_recognition_language = "en-US"

audio_config = speechsdk.audio.AudioConfig(use_default_microphone=True)
speech_recognizer = speechsdk.SpeechRecognizer(
    speech_config=speech_config, audio_config=audio_config
)

print("Speak into your microphone.")
result = speech_recognizer.recognize_once_async().get()

if result.reason == speechsdk.ResultReason.RecognizedSpeech:
    print("Recognized: {}".format(result.text))
elif result.reason == speechsdk.ResultReason.NoMatch:
    print("No speech could be recognized: {}".format(result.no_match_details))
elif result.reason == speechsdk.ResultReason.Canceled:
    details = result.cancellation_details
    print("Speech Recognition canceled: {}".format(details.reason))
    if details.reason == speechsdk.CancellationReason.Error:
        print("Error details: {}".format(details.error_details))
```

预期输出：运行后先看到 `Speak into your microphone.`，说话后应看到识别结果。官方页面的输出样例为 `RECOGNIZED: Text=I'm excited to try speech to text.`；示例代码的成功分支打印的是 `Recognized:` 加识别文本。

## 常见问题

| 问题 | 检查点 |
| --- | --- |
| 认证失败或找不到资源 | `SPEECH_KEY` 与 `ENDPOINT` 是否来自同一个 Speech 资源 |
| 提示需要设置密钥与终结点 | 环境变量是否已设置，且在运行程序的同一终端中生效 |
| 没有识别结果 | 麦克风是否可用，说话内容是否在单次识别的时长范围内 |
| SDK 安装或导入失败 | 对照官方快速开始中的运行环境与运行库要求 |

## 清理资源

不再使用时，可在门户中删除 Speech 资源，避免继续计费。若删除资源组，先确认其中的其他资源也不再使用。具体步骤见[快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text)中的清理章节。

## 限制

- 示例使用单次识别（`recognize_once_async`）；较长音频、识别时长限制、SDK 环境要求与其他语言的认证方式见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text)。

## 参考来源

- [语音转文字快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text)：门户试用、代码示例与前置条件。
- [Azure Speech 概览](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview)：语音服务的能力范围与资源概述。
- [Speech 区域支持](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions)：区域名称与可用性。
