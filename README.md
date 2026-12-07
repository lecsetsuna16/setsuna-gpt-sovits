# 小木曽雪菜 · GPT-SoVITS v2

这里收录了雪菜桌宠使用的一套普通说话权重，以及 **15 个情绪标签对应的 11 组日语参考音频和文本**。切换情绪时使用同一对权重，选择对应的参考音频即可。

## 快速试用

1. 在兼容 GPT-SoVITS v2 的推理环境中，加载 GPT 权重 [setsuna_ext_normal-e25.ckpt](setsuna_ext_normal-e25.ckpt) 和 SoVITS 权重 [setsuna_ext_normal_e12_s708.pth](setsuna_ext_normal_e12_s708.pth)。
2. 选择 [smile.wav](references/smile.wav)，把 [smile.txt](references/smile.txt) 的内容填入参考文本，参考语言选择日语（`ja`）。
3. 输入要合成的新台词，选择对应的目标语言。切换情绪时同步更换 WAV 和同名 TXT。

## 情绪索引

[emotions.json](emotions.json) 保留桌宠实际使用的标签、文件名、日文标注和语言。相同录音只存一份，共用录音的标签列在同一行。音频和文本均可在 [references](references/) 中找到。

| 情绪 | 桌宠标签 | 参考音频 | 时长 | 日文标注 |
| --- | --- | --- | ---: | --- |
| 微笑、闭眼微笑、大笑 | `<E:smile>` `<E:smile_closed>` `<E:laugh>` | [smile.wav](references/smile.wav) | 5.48 秒 | [文本](references/smile.txt) |
| 生气 | `<E:angry>` | [angry.wav](references/angry.wav) | 6.23 秒 | [文本](references/angry.txt) |
| 难过、哭泣 | `<E:sad>` `<E:cry>` | [sad.wav](references/sad.wav) | 7.76 秒 | [文本](references/sad.txt) |
| 认真、中性 | `<E:serious>` `<E:neutral>` | [serious.wav](references/serious.wav) | 8.32 秒 | [文本](references/serious.txt) |
| 思考 | `<E:thinking>` | [thinking.wav](references/thinking.wav) | 7.96 秒 | [文本](references/thinking.txt) |
| 惊讶 | `<E:surprised>` | [surprised.wav](references/surprised.wav) | 3.97 秒 | [文本](references/surprised.txt) |
| 不满 | `<E:dislike>` | [dislike.wav](references/dislike.wav) | 5.13 秒 | [文本](references/dislike.txt) |
| 坏笑 | `<E:smirk>` | [smirk.wav](references/smirk.wav) | 9.98 秒 | [文本](references/smirk.txt) |
| 尴尬 | `<E:embarrassed>` | [embarrassed.wav](references/embarrassed.wav) | 6.27 秒 | [文本](references/embarrassed.txt) |
| 担心 | `<E:worry>` | [worry.wav](references/worry.wav) | 8.34 秒 | [文本](references/worry.txt) |
| 害羞 | `<E:shy>` | [shy.wav](references/shy.wav) | 4.62 秒 | [文本](references/shy.txt) |

## 下载与校验

两份权重使用 Git LFS 存储，录音与文本可直接下载。安装 Git LFS 后运行以下命令。

```sh
git lfs install
git clone https://github.com/lecsetsuna16/setsuna-gpt-sovits.git
cd setsuna-gpt-sovits
git lfs pull
git lfs fsck
```

如果模型文件只有几百字节，说明下载到的是 LFS 指针。可用 [SHA256SUMS](SHA256SUMS) 核对权重、音频、文本和映射表。

## 在桌宠中使用

以 `packs/setsuna/` 为根目录，将两份权重放入 `models/sovits/`，将 `emotions.json` 放入 `logic/`，将 `references/` 下的 WAV 放入 `assets/audio/extracted_ogg/`。桌宠直接从 JSON 读取参考文本。模型版本选择 `v2`。

| 配置字段 | GPT-SoVITS v2 参数 | 用法 |
| --- | --- | --- |
| `ref_wav` | `ref_audio_path` | 指向推理服务所在电脑上的对应 WAV 文件 |
| `ref_text` | `prompt_text` | 参考音频中的日文台词 |
| `ref_lang` | `prompt_lang` | 日语，取值 `ja` |

## 素材说明

本仓库公开分享桌宠使用的配套文件。语音权重来自第三方模型，相关角色、录音、文本和权重的权利归各自权利人所有。公开下载不代表另行授予这些素材的商用或再分发许可。使用前请核对原始授权，发布合成语音时请明确标注 AI 合成。

仓库不包含桌宠程序、推理环境、通用预训练模型、训练集或 RVC 翻唱权重。
