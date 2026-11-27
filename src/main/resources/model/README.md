# bge-reranker 模型说明

本目录需要放置 bge-reranker 重排序模型文件，用于 RAG 检索结果的重排序（Reranking）。

## 为什么模型文件不在仓库里

`model_quantized.onnx`（约 544MB）超过了 GitHub 单文件 100MB 的限制，因此**未随仓库提交**。

## 如何获取模型

请自行下载 BAAI/bge-reranker 系列模型，并转换为 ONNX 格式后放到本目录：

1. 下载模型（HuggingFace）：
   - https://huggingface.co/BAAI/bge-reranker-v2-m3
   - 或 https://huggingface.co/BAAI/bge-reranker-large

2. 转换为 ONNX（推荐使用 optimum）：
   ```bash
   optimum-cli export onnx --model BAAI/bge-reranker-v2-m3 ./model
   ```

3. 将转换后的文件放到本目录，文件名需与代码加载逻辑一致：
   ```
   model/bge-reranker-model/
   ├── model_quantized.onnx   # ONNX 模型（量化版）
   └── tokenizer.json         # 分词器
   ```

## 注意

- `tokenizer.json` 体积小，已随仓库提交。
- 若本地已有模型文件，可直接复用，不影响运行。
