---
name: "Dust（Sandflow）"
genre: "link-asset"
url: "https://sandflow.ai/dust/"
pricing: "unknown"
pricing_detail: "公式ページに価格情報の記載を確認できず。"
signup_required: false
flags: ["unverified"]
risk_notes: "投稿記載の3DCodeBenchの各スコアと、人物・動物や画像テクスチャに関する制約は、今回確認した公式案内ページとComfyUI READMEでは裏付けられなかったため掲載内容には含めない。ComfyUI READMEはmacOSを未テストとしている。"
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2133053692568100982"]
fetched_at: "2026-12-26T05:10:58.915095+00:00"
---

# Dust（Sandflow）

## 目的

- 画像またはテキストから、部品や寸法をコードで編集できる3Dアセットを生成するDustの公式案内。SandflowはDustを2B、4B、9Bのモデルとして紹介している。

## 何ができるか

- 公式ComfyUI READMEによると、1〜4枚の画像または短いテキストからSand3Dプログラムを生成し、別プロセスで実行してGLBを出力する。ComfyUI 0.47.0以降、NVIDIA GPU、システムRAM 32GBが要件として記載されている。READMEにはVRAM別モデルファイルの目安と、ComfyUI Managerまたはカスタムノードへの導入、モデル配置、テンプレート実行手順がある。記載された機能・要件は公式資料に基づくもので、ここでは独立した実機検証をしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: モデルウェイト: CC BY-NC 4.0。（出典: https://huggingface.co/Sandflow/dust-research-v1-9b）
商用利用: Dust 9Bの重みはCC BY-NC 4.0。商用ゲーム用アセット生成についてSandflowは「commercial use of the weights」であり同ライセンス単独では対象外と回答し、個別の書面許諾を案内。生成物単体の商用利用条件は明確に確認できないため、許諾なしで可能とは断定できない。fetched_at: 2026-12-26（出典: https://huggingface.co/Sandflow/dust-research-v1-9b/discussions/2）
クレジット表記: CC BY-NC 4.0対象のDust 9Bモデル重みにはライセンス上の表示・帰属条件がある。生成された3Dアセットに個別クレジットが必要か、指定表記は何かは配布ページで確認できず、モデルの条件から生成物への適用は断定しない。fetched_at: 2026-12-26（出典: https://huggingface.co/Sandflow/dust-research-v1-9b）
対応ファイル形式: Dust 9Bモデル配布物の一覧には model.safetensors（18.8 GB）、tokenizer.json、vocab.json、merges.txt、config.json、generation_config.json、preprocessor_config.json、video_preprocessor_config.json、chat_template.jinja、QWEN_LICENSE、README.mdが記載。対応形式・各形式のバージョン指定は確認できず。fetched_at: 2026-12-26（出典: https://huggingface.co/Sandflow/dust-research-v1-9b/tree/main）

## 料金

- 公式案内ページと確認した公式READMEに料金の記載を確認できず。

## 登録の要否

- 公式案内ページの閲覧とREADME記載のローカル導入手順に、アカウント登録が必要との記載は確認できず。

## 変更履歴

- 2026-12-26: 初回登録
