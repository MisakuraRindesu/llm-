<div align="center">
  <h1>大语言模型文本翻译</h1>
</div>

---

## 📦 模型下载

|  参数量 |       版本       |                                                               下载链接                                                               | 推荐显存 |
| :--: | :------------: | :------------------------------------------------------------------------------------------------------------------------------: | :--: |
|  14B | v1.0 (Qwen2.5) |  [https://huggingface.co/SakuraLLM/Sakura-14B-Qwen2.5-v1.0-GGUF](https://huggingface.co/SakuraLLM/Sakura-14B-Qwen2.5-v1.0-GGUF)  | 12G+ |
|  7B  | v1.0 (Qwen2.5) |   [https://huggingface.co/SakuraLLM/Sakura-7B-Qwen2.5-v1.0-GGUF](https://huggingface.co/SakuraLLM/Sakura-7B-Qwen2.5-v1.0-GGUF)   |  8G+ |
| 1.5B | v1.0 (Qwen2.5) | [https://huggingface.co/SakuraLLM/Sakura-1.5B-Qwen2.5-v1.0-GGUF](https://huggingface.co/SakuraLLM/Sakura-1.5B-Qwen2.5-v1.0-GGUF) |  4G+ |

> 无法访问 HuggingFace 时，可将链接中的 `huggingface.co` 替换为 `hf-mirror.com`。

<details>
<summary>📜 历史版本模型</summary>

| 参数量 |        版本        |                                                                  下载链接                                                                  |
| :-: | :--------------: | :------------------------------------------------------------------------------------------------------------------------------------: |
| 32B |  v0.9 (Qwen1.5)  |   [https://huggingface.co/SakuraLLM/Sakura-32B-Qwen2beta-v0.9-GGUF](https://huggingface.co/SakuraLLM/Sakura-32B-Qwen2beta-v0.9-GGUF)   |
| 14B | v0.9.2 (Qwen1.5) | [https://huggingface.co/SakuraLLM/Sakura-14B-Qwen2beta-v0.9.2-GGUF](https://huggingface.co/SakuraLLM/Sakura-14B-Qwen2beta-v0.9.2-GGUF) |
|  7B | v2.6 (GalTransl) |                [https://huggingface.co/SakuraLLM/GalTransl-7B-v2.6](https://huggingface.co/SakuraLLM/GalTransl-7B-v2.6)                |

</details>

---

## 🚀 快速开始

本项目支持多种推理方式：

* OpenAI API 兼容调用（推荐，适用于 llama.cpp server / vLLM 等）
* 自定义 Prompt 拼接（直接构造完整 prompt 字符串）
* 术语表增强翻译（部分版本支持）
* 低温稳定推理（减少退化与随机性）

---

## 🧠 推理方式与 Prompt 规范

### 1) OpenAI API `messages` 格式（推荐）

适用于本地部署的 OpenAI 兼容服务（如 llama.cpp server / vLLM）。

> 说明：以下示例将输入按“行”组织，并通过 `\n` 拼接为一个段落输入。

```python
input_text_list = ['a', 'bb', 'ccc', ...]  # 每个元素代表一行文本
raw_text = "\n".join(input_text_list)

messages = [
    {
        "role": "system",
        "content": "你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。"
    },
    {
        "role": "user",
        "content": "将下面的日文文本翻译成中文：" + raw_text
    }
]
```

---

### 2) 自定义 Prompt 拼接（按模型版本选择）

不同版本模型需要不同 Prompt 构造方式。

#### v1.0pre1（支持术语表）

##### 2.1 构造术语表（可选）

```python
gpt_dict = [{
  "src": "原文1",
  "dst": "译文1",
  "info": "注释信息1",
},]

gpt_dict_text_list = []

for gpt in gpt_dict:
    src = gpt['src']
    dst = gpt['dst']
    info = gpt['info'] if "info" in gpt.keys() else None

    if info:
        single = f"{src}->{dst} #{info}"
    else:
        single = f"{src}->{dst}"

    gpt_dict_text_list.append(single)

gpt_dict_raw_text = "\n".join(gpt_dict_text_list)
```

##### 2.2 构造完整 Prompt

```python
user_prompt = (
    "根据以下术语表（可以为空）：\n"
    + gpt_dict_raw_text
    + "\n将下面的日文文本根据对应关系和备注翻译成中文："
    + japanese
)

prompt = (
    "<|im_start|>system\n"
    "你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。"
    "<|im_end|>\n"
    "<|im_start|>user\n"
    + user_prompt +
    "<|im_end|>\n"
    "<|im_start|>assistant\n"
)
```

##### 2.3 术语表为空时（推荐简化）

```python
user_prompt = "将下面的日文文本翻译成中文：" + japanese

prompt = (
    "<|im_start|>system\n"
    "你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。"
    "<|im_end|>\n"
    "<|im_start|>user\n"
    + user_prompt +
    "<|im_end|>\n"
    "<|im_start|>assistant\n"
)
```

---

#### v0.9 Prompt 格式（文本拼接版）

Prompt 模板：

```
<|im_start|>system
你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。<|im_end|>
<|im_start|>user
将下面的日文文本翻译成中文：日文第一行
日文第二行
...
日文第n行<|im_end|>
<|im_start|>assistant
```

对应代码：

```python
input_text_list = ['a', 'bb', 'ccc']
raw_text = "\n".join(input_text_list)

prompt = (
    "<|im_start|>system\n"
    "你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。"
    "<|im_end|>\n"
    "<|im_start|>user\n"
    "将下面的日文文本翻译成中文：" + raw_text +
    "<|im_end|>\n"
    "<|im_start|>assistant\n"
)
```

---

#### v0.8 Prompt 格式（已不推荐）

```python
input_text = ""
query = "将下面的日文文本翻译成中文：" + input_text
prompt = "<reserved_106>" + query + "<reserved_107>"
```

> v0.8 已不再支持基于 transformer 的调用方式。

---

## ⚙ 推理与解码参数推荐

| 参数                 | 推荐值  |
| ------------------ | ---- |
| temperature        | 0.1  |
| top_p              | 0.3  |
| do_sample          | True |
| num_beams          | 1    |
| repetition_penalty | 1    |
| max_new_tokens     | 512  |
| min_new_tokens     | 1    |

### 若出现退化问题

* 增加 `frequency_penalty`
* 推荐范围：`0.1 ~ 0.2`

---

## 🌐 OpenAI API 调用示例

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed"
)

response = client.chat.completions.create(
    model="translator",
    messages=[
        {
            "role": "system",
            "content": "你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文"
        },
        {
            "role": "user",
            "content": "将下面的日文文本翻译成中文：\n" + japanese_text
        }
    ],
    temperature=0.1,
    top_p=0.3,
    max_tokens=512
)

print(response.choices[0].message.content)
```

---

## 🔧 集成工具

| 使用场景         | 推荐工具                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| 轻小说网站        | [https://books.fishhawk.top/](https://books.fishhawk.top/)                                             |
| Galgame 实时翻译 | [https://github.com/HIllya51/LunaTranslator](https://github.com/HIllya51/LunaTranslator)               |
| 制作翻译补丁       | [https://github.com/XD2333/GalTransl](https://github.com/XD2333/GalTransl)                             |
| RPG 游戏翻译     | [https://github.com/NEKOparapa/AiNiee](https://github.com/NEKOparapa/AiNiee)                           |
| 漫画翻译         | [https://github.com/zyddnys/manga-image-translator](https://github.com/zyddnys/manga-image-translator) |

---

## 📋 v1.0 标准 Prompt 示例（术语表版本）

```python
gpt_dict = [
    {"src": "原文1", "dst": "译文1", "info": "注释1"},
    {"src": "原文2", "dst": "译文2"}
]

gpt_dict_text = "\n".join([
    f"{g['src']}->{g['dst']} #{g['info']}" if "info" in g else f"{g['src']}->{g['dst']}"
    for g in gpt_dict
])

prompt = (
    "你是一个轻小说翻译模型。\n"
    "请严格按照术语表翻译。\n"
    "术语表：\n"
    f"{gpt_dict_text}\n\n"
    "待翻译文本：\n"
    + japanese_text
)
```

---

## 📌 项目简介

本项目基于：

* SFT（Supervised Fine-Tuning）
* RLHF（Reinforcement Learning from Human Feedback）

重点优化方向：

* 角色人称一致性
* 专有名词稳定性
* 轻小说风格表达
* 对话语气还原
* 情绪细粒度语义处理

---

## ✅ 使用建议

* 低温推理（`0.05–0.2`）可提升稳定性
* 术语表可用于保证专有名词与固定译法一致性
* 长文本建议分段翻译
* 尽量保持上下文连续输入，以提升指代与语气一致性
