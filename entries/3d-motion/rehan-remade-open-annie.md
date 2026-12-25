---
name: "open-annie"
genre: "3d-motion"
url: "https://github.com/rehan-remade/open-annie"
flags: ["unverified"]
risk_notes: "遅延・費用・衝突判定の数値は作者の報告。実機での再現性は未確認。GPT-Live-1の利用には対応するOpenAI APIキー、JevにはTypeSafeキーが必要。コードと素材のライセンスは異なる。Windows向けの起動手順はREADMEに記載がない。"
repo: "rehan-remade/open-annie"
stars: 132
forks: 29
open_issues: 0
size_kb: 68874
language: "Python"
created: "2026-10-07"
updated: "2026-10-07"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TiagerBao/status/2133559214308217178"]
fetched_at: "2026-12-25T02:52:37.111345+00:00"
---

# open-annie

## 出来ること

- ブラウザ内の3Dキャラクターと音声で対話できる。GPT-Live-1がWebRTCで音声を担当し、Jevが会話の文字起こしから表情・ジェスチャー・身体動作を選択する。音声から口形を推定し、Jevの応答が失敗した場合はローカルのルールに切り替える。アバター、衣装、口パク方式をURLパラメーターで変更できる。

## 目的・背景

- 音声対話と身体表現を並行して動かす構成。作者によると、ブラウザで描画し、音声と動作選択を別のモデルに分担させる。動作はインストール済みクリップに限定し、信頼度判定や発話内容に応じた制御を通す。READMEでは97秒の収録で51回のJev判断、中央値118ms、Jev費用0.0026米ドルと報告している。

## 依存関係

- ライブ対話にはGPT-Liveアクセス権のあるOpenAI APIキーとTypeSafe APIキーが必要。ローカルブローカーのセットアップにPython 3.12とuvを使用する。ブラウザ側ではCDNのimport mapを使用し、HeadAudioを口形推定に利用する。Blenderはモーション素材の制作工程で使用される。

## 実行条件

- キーなしのスクリプトプレビューと収録済みセッションの再生を利用できる。ライブ対話ではマイク許可が必要。READMEのローカル起動例はUnix系のパス表記を使用する。マイク音声はOpenAI、文字起こしはTypeSafeへ送信されると作者は説明している。コードはApache-2.0。モーションパックはCC0、アバターは個別の条件に従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのクローン内で `python3 -m http.server 8080` を実行し、プレビューを開く。ライブ対話には `.env.example` を `.env` にコピーして `OPENAI_API_KEY` と `TYPESAFE_API_KEY` を設定する。`cd broker` の後、`uv venv .venv --python 3.12`、`uv pip install --python .venv/bin/python -r requirements.txt`、`.venv/bin/python local.py` を実行し、画面でマイクを許可する。ライブ画面のURLは提供されたREADMEでは省略されている。

## 変更履歴

- 2026-12-25: 初回登録
