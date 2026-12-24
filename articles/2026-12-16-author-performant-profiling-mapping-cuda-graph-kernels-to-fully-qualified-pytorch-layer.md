---
name: "Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names"
genre: "article"
url: "https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2136026560885100927"]
fetched_at: "2026-12-24T20:13:30.986332+00:00"
---

# Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names

## テーマ

- CUDA Graphとtorch.compileを有効にしたモデルで、GPUカーネルを呼び出し元のPyTorchレイヤー名（FQN）に対応付け、プロファイラのトレースからモデル層をたどる方法。

## 著者の主張

- 記事は、Inductorのコンパイル時に既存のmark_kernels() APIでカーネルにモジュール名を記録し、CUDA 13.1がグラフノードに割り当てる永続node IDをキーにして、実行後のトレースと保存済み対応表を結合する手法を説明している。融合されたTritonカーネルではレイヤー名を「+」で連結すると述べる。著者らは追加の実行時オーバーヘッドやトレースへの追加情報がなく、プロファイリングを途中から開始・停止しても対応付けられると説明している。小規模な例では15カーネルを対応付けたと報告。

## 裏取り・注意点

- 記事に記載された要件はCUDA 13.1以降とcuda-python。InductorのCUDA Graph設定に加え、torch._inductor.config.triton.cudagraph_kernel_annotations=Trueを有効化し、ウォームアップ後にsave_kernel_annotations()で対応表を保存する。Nsight Systemsでは--cuda-graph-trace nodeを指定してSQLiteへ出力し、CUPTI_ACTIVITY_KIND_KERNEL.graphNodeIdと対応表を結合する手順が示されている。PyTorch ProfilerでChrome trace内のgraph node idを照合する例もある。これらの機能・効果や15カーネルの例は公式記事の説明・報告に基づき、ここでは独立した実機検証をしていない。SGLang、TensorRT-LLM、vLLMへの統合は記事公開時点で進行中と記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PyTorch公式ブログ『Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names』。記事本文に仕組み、要件、Nsight SystemsとPyTorch Profilerの手順例を掲載。

## 変更履歴

- 2026-12-24: 初回登録
