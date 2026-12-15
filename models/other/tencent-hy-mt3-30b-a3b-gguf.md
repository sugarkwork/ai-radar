---
name: "Tencent Hy-MT3-30B-A3B-GGUF"
genre: "other"
url: "https://huggingface.co/tencent/Hy-MT3-30B-A3B-GGUF"
model: "tencent/Hy-MT3-30B-A3B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "必要な実行メモリ、推奨ハードウェア条件、実用速度は確認した資料に明記されていない。Tencentが報告する比較・効果は独立実測ではない。投稿の「普通のPCで高速動作」は裏付けを確認できない。"
downloads: 159527
likes: 694
created: "2026-11-17"
updated: "2026-11-27"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2126304659891687514"]
fetched_at: "2026-12-15T08:30:53Z"
---

# Tencent Hy-MT3-30B-A3B-GGUF

## 出来ること

- TencentのREADMEはHy-MT3を多言語テキスト翻訳モデルと説明し、用語や文体を指定する翻訳例、プレースホルダー等を含むゲーム翻訳の評価項目、OCRを介した画像翻訳への適用を紹介しています。GGUF配布READMEにはllama.cppのサーバーおよびCLIで使う手順があります。画像翻訳への言及はOCRを介する利用シナリオであり、このGGUFが画像を直接入力するモデルだとは確認できません。

## 目的・背景

- TencentはHy-MT3を同社の第3世代多言語翻訳モデルと説明し、30B-A3B版はMoEで3Bのパラメーターを活性化すると記載しています。誤訳を含むサンプル43%減、漏れ・追加74%減、指示追従エラー40%減という数値や他モデルとの比較は、TencentのREADMEに記載された評価報告です。READMEでは実世界シナリオデータを用いた評価と説明していますが、独立検証結果ではありません。

## 収録ファイル

- 対象はTencentが公開するHy-MT3-30B-A3BのGGUF版です。Hugging FaceのモデルカードにはQ4_K_M 19.5 GB、Q8_0 32.8 GBと表示されています。Q4_K_Mの使用例はREADMEにも掲載されています。投稿にあるIQ2約13 GBは今回確認した一次資料で裏付けられませんでした。

## 実行条件

- READMEはllama.cppを使い、macOS/Linuxではインストールスクリプト、WindowsではWinGetを案内しています。Q4_K_M指定でサーバーまたはCLIを起動する例があります。必要メモリ、推奨GPU/CPU、実用速度の具体値は確認した資料に記載されていません。

対応言語: TencentのREADMEはHy-MT3の対応言語を102言語と説明し、対応言語一覧を掲載。（出典: https://huggingface.co/tencent/Hy-MT3-30B-A3B-GGUF/blob/main/README.md）
日本語対応: Tencent READMEの対応言語一覧にJapanese（ja）が含まれる。（出典: https://huggingface.co/tencent/Hy-MT3-30B-A3B-GGUF/blob/main/README.md）

## 使い方

- README掲載例（macOS/Linux）は `curl -LsSf https://llama.app/install.sh | sh` でllama.cppを導入し、`llama serve -hf tencent/Hy-MT3-30B-A3B-GGUF:Q4_K_M` でローカルのOpenAI互換サーバーを起動するか、`llama cli -hf tencent/Hy-MT3-30B-A3B-GGUF:Q4_K_M` でCLIから実行します。Windowsでは `winget install llama.cpp` の後、同じserve/cliコマンドを使用する例です。実際のダウンロードや実行は行っていません。

## 変更履歴

- 2026-12-15: 初回登録
