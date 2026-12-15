---
name: "Confucius4-R2T2-GGUF"
genre: "other"
url: "https://huggingface.co/netease-youdao/Confucius4-R2T2-GGUF"
model: "netease-youdao/Confucius4-R2T2-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "モデル重みの利用条件はNetEase Model Use License Agreementへのリンクが示されているが、GGUF README内では条件の詳細を確認できないため、利用前にライセンス本文を確認してください。READMEにある機能説明・性能評価は配布者側の記載であり、ここでは独立に検証していません。GGUFリポジトリの言語メタデータは中国語のみだが、これだけでは他言語への対応・非対応は確定できません。"
downloads: 6348
likes: 35
created: "2026-09-20"
updated: "2026-09-20"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120488222471987353"]
fetched_at: "2026-12-15T07:59:48.440419+00:00"
---

# Confucius4-R2T2-GGUF

## 出来ること

- NetEase Youdaoの公式READMEは、この配布物をConfucius4-R2T2向けのGGUF版と説明し、ストリーミング自動音声認識モデルであること、デコードチャンクを80 msから2秒の範囲で設定できることを記載しています。これらは配布者の説明であり、実機での動作や効果を独立に確認したものではありません。

## 目的・背景

- 公式READMEによると、このリポジトリはConfucius4-R2T2のGGUF配布物です。低遅延のストリーミング音声認識を用途として掲げています。

## 収録ファイル

- README記載のファイルは、Confucius4-R2T2-f16.gguf（3.2 GiB）、Confucius4-R2T2-Q8_0.gguf（1.7 GiB）、Confucius4-R2T2-Q4_K_M.gguf（1.0 GiB）、およびmmproj補助ファイル2種（f16: 0.6 GiB、Q8_0: 0.3 GiB）です。READMEは低ビット版をf16 GGUFから量子化したものと記載しています。

## 実行条件

- 公式READMEはllama.cppを使う手順としてmacOS/Linux、Windowsのwinget、既成バイナリ、ソースビルドを掲載しています。さらにOllama、Docker Model Runner、Lemonade向けの例もあります。メモリやGPUなど、各環境での必要リソース条件は対象READMEからは確認できません。

対応言語: GGUF対象リポジトリのメタデータには中国語（zh）が記載されている。メタデータだけでは対応言語全体を確定できない。（出典: https://huggingface.co/netease-youdao/Confucius4-R2T2-GGUF/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例では、macOS/Linuxで `curl -LsSf https://llama.app/install.sh | sh` を実行して導入し、`llama serve -hf netease-youdao/Confucius4-R2T2-GGUF:Q4_K_M` でローカルのOpenAI互換サーバーを起動するか、`llama cli -hf netease-youdao/Confucius4-R2T2-GGUF:Q4_K_M` でCLI推論を行います。WindowsのREADME例は `winget install llama.cpp` の後に同じ `llama serve` / `llama cli` コマンドを使います。Ollamaの例は `ollama run hf.co/netease-youdao/Confucius4-R2T2-GGUF:Q4_K_M` です。これはREADMEに記載された手順で、ここでは実行していません。

## 変更履歴

- 2026-12-15: 初回登録
