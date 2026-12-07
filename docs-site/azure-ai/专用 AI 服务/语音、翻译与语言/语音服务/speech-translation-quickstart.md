---
title: 语音翻译快速开始
slug: speech-translation-quickstart
category: 专用 AI 服务 > 语音、翻译与语言 > 语音服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-translation
read_scope: 正文已读
---

用 Speech SDK 的 Python 示例，把麦克风采集的一句英语识别为文字，并翻译成一种目标语言。运行需要 Speech 资源、资源密钥、资源终结点和 Python 环境。官方快速开始还包括 C# 与 JavaScript 等语言的示例，本页只保留 Python。

## 前置条件

| 项 | 要求 | 备注 |
| --- | --- | --- |
| Azure 订阅与 Speech 资源 | 必需 | 创建资源后，在资源中查看密钥与终结点，步骤见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-translation) |
| 麦克风 | 必需 | 示例使用默认麦克风；读取音频文件的写法见官方快速开始 |
| Python 与 Speech SDK | 必需 | 安装包为 `azure-cognitiveservices-speech` |

## 步骤

### 设置环境变量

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

`setx` 写入的变量在新打开的终端中生效；`export` 只对当前终端生效。不要把密钥写入代码。

### Python 示例

1. 确认运行程序的终端能读取 `SPEECH_KEY`（资源密钥）与 `ENDPOINT`（资源终结点，形如 `https://<资源名>.cognitiveservices.azure.com`）。与[语音转文字快速开始](https://docs.lunalight.top/article/speech-to-text-quickstart)使用同一组变量名。
2. 安装 Speech SDK：`pip install azure-cognitiveservices-speech`。
3. 把下面的代码保存为 `speech_translation.py` 并运行：`python speech_translation.py`。

示例改编自官方快速开始的 Python 代码。

```python
import os
import azure.cognitiveservices.speech as speechsdk


def recognize_and_translate():
    speech_translation_config = speechsdk.translation.SpeechTranslationConfig(
        subscription=os.environ.get("SPEECH_KEY"),
        endpoint=os.environ.get("ENDPOINT"),
    )
    speech_translation_config.speech_recognition_language = "en-US"

    to_language = "it"
    speech_translation_config.add_target_language(to_language)

    audio_config = speechsdk.audio.AudioConfig(use_default_microphone=True)
    translation_recognizer = speechsdk.translation.TranslationRecognizer(
        translation_config=speech_translation_config, audio_config=audio_config
    )

    print("Speak into your microphone.")
    result = translation_recognizer.recognize_once_async().get()

    if result.reason == speechsdk.ResultReason.TranslatedSpeech:
        print("Recognized: {}".format(result.text))
        print("Translated into '{}': {}".format(to_language, result.translations[to_language]))
    elif result.reason == speechsdk.ResultReason.NoMatch:
        print("No speech could be recognized: {}".format(result.no_match_details))
    elif result.reason == speechsdk.ResultReason.Canceled:
        details = result.cancellation_details
        print("Speech Recognition canceled: {}".format(details.reason))
        if details.reason == speechsdk.CancellationReason.Error:
            print("Error details: {}".format(details.error_details))
            print("Did you set the speech resource key and endpoint values?")


recognize_and_translate()
```

### 预期输出

运行后先输出提示语 `Speak into your microphone.`。说完一句英语后，识别成功时还会输出两行：

- `Recognized:` 之后是识别出的英语原文。
- `Translated into '<目标语言代码>':` 之后是译文。

若识别失败，输出对应分支的提示：没有识别到语音，或识别被取消并附带错误信息。

![图：语音翻译示例的配置、单次识别与 result.reason 的三种结果分支](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/speech-translation-quickstart-01.png)

### 修改语言

- 识别语言：修改 `speech_recognition_language`，使用带短横线的完整语言代码，例如 `es-ES`。
- 目标语言：修改 `to_language`，通常只写短横线之前的语言代码，例如 `es`。

支持的语言代码以官方快速开始为准。

## 常见问题

| 问题 | 检查点 |
| --- | --- |
| 输出 `Did you set the speech resource key and endpoint values?` | `SPEECH_KEY` 与 `ENDPOINT` 是否已设置，且运行 Python 的终端能读取到。设置环境变量后需要重新打开终端 |
| 认证失败或找不到资源 | `SPEECH_KEY` 与 `ENDPOINT` 是否来自同一个 Speech 资源 |
| 没有识别结果 | 麦克风是否可用，说话内容是否在单次识别的时长范围内 |
| SDK 安装或导入失败 | 对照官方快速开始中的运行环境要求 |

## 清理资源

不再使用时，在门户中删除该 Speech 资源，避免继续计费。若删除资源组，先确认其中的其他资源也不再使用。

## 限制

- 示例使用单次识别（`recognize_once_async`），适合短句。较长音频、持续识别与多语言对话见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-translation)的备注部分。
- 压缩格式音频（如 MP4）需要其他音频输入方式，见官方快速开始的备注部分。
- 支持的语言与 SDK 运行环境以[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-translation)为准。

## 参考来源

- [语音翻译快速开始](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-translation)：Python 示例、前提、环境变量与运行输出的结构。
