---
name: "ComfyUIノード Hunyuan-Trellis2-ROCm：既存メッシュにTRELLIS.2でPBRテクスチャを生成する手順"
genre: "article"
url: "https://vfx-desk.com/articles/comfyui-hunyuan-trellis2-rocm"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "AMD RX 7800 XT・Windows 11の1環境での作者報告であり、記事側では実機検証していない。NVIDIA・Linuxでの動作や他の形状での結果は未確認。処理時間も作者の1画像での計測。モデルの利用条件は個別に異なるため、利用前に各モデルの条件を確認すること。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2134065193470820858"]
fetched_at: "2026-12-23T02:53:25.008339+00:00"
---

# ComfyUIノード Hunyuan-Trellis2-ROCm：既存メッシュにTRELLIS.2でPBRテクスチャを生成する手順

## テーマ

- ComfyUIで既存メッシュをTRELLIS.2の形状潜在表現に変換し、その形を保ったままPBRテクスチャを生成してGLBに書き出す手順を解説する記事。Hunyuan3D 2.1で作成したメッシュを例にしている。

## 著者の主張

- 記事が紹介するノードパックは、メッシュ変換、座標変換、メッシュ整列の3ノードを追加する。作者の説明では、TRELLIS.2のテクスチャ用ノードを使ってベースカラー・メタリック・ラフネスを含むGLBを出力できる。手順は、ComfyUIのcustom_nodesにリポジトリをcloneして再起動し、付属ワークフローを読み込み、画像を選択するもの。7つのモデルを別途用意し、追加ファイルとして形状エンコーダーをmodels/vaeに置く。ComfyUI 0.48.0以降が対象で、記事はAMD RX 7800 XT 16GB、Windows 11、ComfyUI Desktop AMD版、torch 2.9.1+rocm7.2.1での作者の動作報告と、fast 1024・quality 1536のワークフローを紹介している。

## 裏取り・注意点

- 出典の記事にはREADME・setup・benchmarks等に基づく手順、依存モデル、利用条件の説明がある。記事は作者の報告と自らの確認を区別し、ノードを実行していないと明記している。作者のベンチマークはRX 7800 XTと画像1枚に限られ、qualityの約620秒は通し計測ではない。記事によれば、リポジトリのコードはGPL-3.0で、モデル重みは別配布かつ個別の利用条件がある。対応言語について一次資料で確認できる記述はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「ComfyUIノード Hunyuan-Trellis2-ROCm」 https://vfx-desk.com/articles/comfyui-hunyuan-trellis2-rocm

## 変更履歴

- 2026-12-23: 初回登録
