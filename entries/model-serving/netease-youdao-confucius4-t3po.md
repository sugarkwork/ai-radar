---
name: "Confucius4-T3PO"
genre: "model-serving"
url: "https://github.com/netease-youdao/Confucius4-T3PO"
license: "unknown"
flags: ["unverified"]
risk_notes: "README本文では投稿の平均2.82語・COMET 85.65を数値として確認できない。日本語→中国語は作者の観察で、英中以外の品質は厳密に評価されていない。コードのApache 2.0表記はREADMEのバッジによる。サーバー認証は既定で無効。 GitHub APIでライセンスを確認できていません。"
repo: "netease-youdao/Confucius4-T3PO"
stars: 136
forks: 9
open_issues: 1
size_kb: 1203
language: "Python"
created: "2026-09-14"
updated: "2026-10-21"
archived: false
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2136265571922809229"]
fetched_at: "2026-12-25T05:15:16.430378+00:00"
---

# Confucius4-T3PO

## 出来ること

- テキストを文字・単語単位で受け取り、READ/WRITEを判断して翻訳を逐次出力する。確定済み翻訳は書き換えない。low/native/highで品質と遅延の設定を選べる。音声入力は非対応で、音声翻訳には外部のストリーミングASRが必要。

## 目的・背景

- NetEase Youdaoは、対訳データの区間整列、逐次翻訳の初期学習、品質と遅延を同時に扱う強化学習を採用したと説明している。入力履歴の安定した接頭部分を利用してKVキャッシュを再利用する。

## 依存関係

- READMEはPython仮想環境と pip install -e '.[models]' を案内する。vLLM経由の推論、またはプロセス内でHugging Faceの重みを読み込む方式を掲載。GGUF版への配布リンクもある。

## 実行条件

- READMEの例はbashを使用。vLLMのモデル名とクライアントのmodel_idを一致させる。VLLM_BASE_URLを設定するとvLLMを使用し、未設定時は重みを直接読み込む。外部公開時はAPIキー認証を有効にする。必要GPUメモリ・OSの対応範囲は提示されたREADMEでは不明。

対応言語: 中国語↔英語は作者が評価。日本語→中国語は未学習方向で逐次翻訳を観察したとの報告。その他の方向の品質は厳密に評価されていない。（出典: https://github.com/netease-youdao/Confucius4-T3PO）
日本語対応: 作者は日本語→中国語の逐次翻訳を観察。未学習方向であり、品質の厳密な評価は未実施。（出典: https://github.com/netease-youdao/Confucius4-T3PO）

## 最短手順

- 仮想環境を作成して依存関係をインストールし、Hugging FaceまたはModelScopeから重みを取得する。vllm serveでモデルを起動し、.envにVLLM_BASE_URLとVLLM_MODELを設定する。inference.text_inferenceに方向zh2enを指定して入力を行単位で渡す。Python APIではStreamingTextTranslator.feedで入力し、最後にflushする。

## 変更履歴

- 2026-12-25: 初回登録
