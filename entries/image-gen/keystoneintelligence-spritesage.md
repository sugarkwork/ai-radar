---
name: "Sprite Sage"
genre: "image-gen"
url: "https://github.com/keystoneintelligence/spritesage"
repo: "keystoneintelligence/spritesage"
license: "GPL-3.0"
stars: 34
language: "Python"
created: "2025-06-03"
updated: "2026-10-12"
forks: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 13063
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・手順の記載を確認。実機での動作および再現性は未確認。"
open_issues: 0
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/dextune/status/2121241688190419151"]
fetched_at: "2026-12-11T15:17:01.341539+00:00"
---

# Sprite Sage

## 出来ること

- 2Dゲームアートの作成、既存画像の取り込み、アニメーションのフレーム順・個別時間・再生方法の編集、Godot 4向けのPNGスプライトシート・シーン・アニメーションリソースへの書き出しに対応するとREADMEに記載されています。OpenAI、Google、ローカル画像モデルで生成・編集でき、AIプロバイダーなしでも取り込み・編集・書き出しが使えるとされています。

## 目的・背景

- ソロ開発者や小規模チーム向けに、プロジェクト参照、画像生成、アニメーション編集、書き出しを一つのデスクトップ作業環境にまとめるとREADMEは説明しています。

## 依存関係

- クラウド生成には各プロバイダーの認証情報が必要で、料金が発生する場合があります。ローカル生成は互換ハードウェアと別途ダウンロードするエンジン・モデルを必要とします。画像取り込み、アニメーション編集、書き出しにはAIプロバイダー設定は不要です。

## 実行条件

- 配布済みアプリはWindows 64-bit（x64）向けで、Pythonを同梱するとREADMEに記載されています。ローカル生成の自動セットアップはWindows x64とNVIDIA GPUを対象とし、初期収録モデルのセットアップには約41 GiBの容量が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) プロジェクトを作成し、説明や参照画像を追加する。2) 既存アートを取り込むか、モデル接続を設定してスプライトを生成する。3) フレームを並べ替え、時間を調整してアニメーションをプレビューする。4) Godot 4向けにスプライトまたはプロジェクトを書き出す。ローカル生成は Preferences → LLM Settings で LOCAL を選び、Manage local models…からモデルを選択・インストールし、Use modelを選んで設定を保存すると説明されています。

## 変更履歴

- 2026-12-11: 初回登録
