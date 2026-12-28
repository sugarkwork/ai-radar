---
name: "gemma-4-E2B-pro-40L-i1-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/gemma-4-E2B-pro-40L-i1-GGUF"
model: "mradermacher/gemma-4-E2B-pro-40L-i1-GGUF"
license: "gemma"
downloads: 7275
likes: 1
created: "2026-12-09"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2131055338061205506"]
fetched_at: "2026-12-28T02:38:36Z"
---

# gemma-4-E2B-pro-40L-i1-GGUF

## 出来ること

- Firworksのgemma-4-E2B-pro-40LをGGUF形式で量子化したモデルを取得し、対応するローカル推論ソフトで利用できる。配布ページには複数のi1量子化ファイルがあり、例としてQ4_K_Mは約4.0 GBと記載されている。配布者はQ4_K_Mを「fast, recommended」と説明しているが、速度や出力品質は独立検証していない。

## 目的・背景

- 配布者の説明では、Firworksモデルのweighted/imatrix quants。imatrixファイル自体も配布されており、独自量子化の作成用とされている。Firworks側のモデルカードは40層のGemma 4 E2B派生モデルと説明し、学習方式やベンチマーク値を掲載している。これらの学習・性能情報はFirworksの報告であり、このGGUF配布物についての独立実測ではない。

## 収録ファイル

- 配布元の一覧にはimatrixファイルと、i1-IQ1_S、i1-IQ2系、i1-Q2_K系、i1-IQ3系、i1-Q3_K系、i1-IQ4系、i1-Q4系、i1-Q5_K系、i1-Q6_KなどのGGUF量子化がある。Q4_K_Mは約4.0 GBと案内される。配布元はこのリポジトリをvision modelとしており、mmprojファイルがある場合はstatic量子化リポジトリ側に置くと記載している。

## 実行条件

- 配布ページにはllama.cppのmacOS/Linux向けインストール例とWindows向けWinGet例があり、Q4_K_Mを指定したllama serveおよびllama cliの起動コマンドを掲載。Ollama、Docker Model Runner、Transformers等の利用例もある。必要メモリや対応ハードウェアの具体的要件は配布ページで確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例では、macOS/Linuxで `curl -LsSf https://llama.app/install.sh | sh`、Windowsで `winget install llama.cpp` の後、`llama serve -hf mradermacher/gemma-4-E2B-pro-40L-i1-GGUF:Q4_K_M` を実行する。端末から使う例は `llama cli -hf mradermacher/gemma-4-E2B-pro-40L-i1-GGUF:Q4_K_M`。これは配布ページ掲載の手順で、ここでは実機での動作確認はしていない。

## 変更履歴

- 2026-12-28: 初回登録
