---
name: "DuplexKV"
genre: "tts-audio"
url: "https://github.com/jungwon-choi/DuplexKV"
flags: ["unverified"]
risk_notes: "リポジトリ自体のライセンスは不明。対応バックボーンには個別の利用条件がある。 GitHub APIでライセンスを確認できていません。"
repo: "jungwon-choi/DuplexKV"
stars: 6
forks: 0
open_issues: 0
size_kb: 15963
language: "Python"
created: "2026-12-17"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134120078044209487"]
fetched_at: "2026-12-22T14:44:40.139713+00:00"
---

# DuplexKV

## 出来ること

- MiniCPM-o 4.5とRaon-SpeechChatを対象に、固定トークン予算でKVキャッシュを管理する。作者によると、L0-Gateのスコア、attention、recencyを使って破棄対象を選び、JETで生成応答に対するLLM判定を利用してゲートを調整する。

## 目的・背景

- 全二重音声対話では無音中も音声フレームがキャッシュに追加される。作者はキャッシュ量の制限と、破棄後の応答内容の維持を目的としている。

## 依存関係

- READMEではConda環境、固定版の上流コード、モデル重み、Behavior-SD、Full-Duplex-Bench、otoSpeechを使用する。JETの判定にはOpenAI互換エンドポイントが必要。

## 実行条件

- READMEの学習構成はMiniCPM-oが1ノード8 GPU、Raonが2ノード各8 GPU。重みは各約19 GB、Behavior-SDは約180 GB。Raonの音声デコーダーはノードによって出力が異なるため、READMEは再現実行に --no-compile-audio を案内している。

対応言語: 自然言語の対応範囲はREADMEでは不明。（出典: https://github.com/jungwon-choi/DuplexKV）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象モデルの environment/minicpm.yml または environment/raon.yml でConda環境を作成し、scripts/fetch_upstream.sh で上流を取得する。重みも取得する場合は FETCH_WEIGHTS=1 を指定する。READMEのData節に従い fetch、align、records を実行し、scripts/train.sh で対象モデルを学習する。JETは rollout、judge、build、train の順に実行する。評価には scripts/evaluate.sh を使う。

## 変更履歴

- 2026-12-22: 初回登録
