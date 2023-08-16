LLaMA (Large Language Model Meta AI)
---
2023年2月に公開されたMeta社が開発している研究者向けの大規模言語モデル

- https://ai.meta.com/blog/large-language-model-llama-meta-ai/
- https://github.com/facebookresearch/llama

パラメータ数により、4つのモデル
- 7B（70億）
- 13B（130億）
- 30B（300億）
- 65B（650億）

Pythonで利用する場合はライブラリ [llama-cpp-python](https://pypi.org/project/llama-cpp-python/) を使い、
```
import llama_cpp

model = llama_cpp.Llama(model_path=<file path>, n_ctx=2048)
```
でインスタンス化し、
```
output = model.create_completion(prompt, ...)
```
でテキストを生成する。