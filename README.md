# 小木曽雪菜 · GPT-SoVITS v2

雪菜桌宠当前使用的普通说话音色。两份推理权重配套使用，原始文件名和内容均保留。

| 用途 | 文件 | 训练标记 |
| --- | --- | --- |
| GPT 语义模型 | `setsuna_ext_normal-e25.ckpt` | e25 |
| SoVITS 声学模型 | `setsuna_ext_normal_e12_s708.pth` | e12，s708 |

## 下载与校验

安装 Git LFS 后执行以下命令。

```sh
git lfs install
git clone https://github.com/lecsetsuna16/setsuna-gpt-sovits.git
cd setsuna-gpt-sovits
git lfs pull
git lfs fsck
```

可用 `SHA256SUMS` 核对原始权重。若下载到的文件只有几百字节，请确认 Git LFS 已取回实际模型。

## 加载

在兼容 GPT-SoVITS v2 的推理环境中分别选择上面的 GPT 和 SoVITS 权重。使用时另备适合的参考音频与对应文本。恢复到雪菜桌宠时，两个文件放在 `packs/setsuna/models/sovits/`，语音版本设为 `v2`。

仅用于个人备份。仓库不包含推理环境、通用预训练模型、参考录音、训练数据、桌宠程序或 RVC 翻唱权重。原模型及相关素材的权利归各自权利人所有。
