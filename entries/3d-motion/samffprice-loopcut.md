---
name: "Loopcut"
genre: "3d-motion"
url: "https://github.com/samffprice/loopcut"
flags: ["unverified"]
risk_notes: "READMEによると配布ビルドは未署名。会話のテキストログを90日間保持する設定がある。無料枠の上限は添付READMEでは不明。"
repo: "samffprice/loopcut"
stars: 194
forks: 27
open_issues: 8
size_kb: 1289130
language: "C++"
created: "2026-09-19"
updated: "2026-11-22"
archived: false
license: "GPL-3.0"
commits_30d: 1
commits_90d: 33
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h0russs/status/2122037890712580318"]
fetched_at: "2026-12-21T12:44:35.743570+00:00"
---

# Loopcut

## 出来ること

- Blender内で自然言語の指示からPythonを生成・実行し、オブジェクト整理、法線修正、モディファイア順序の変更、照明設定、書き出しなどを支援する。READMEによると、変更内容の表示、ビューポートによる確認、参照画像との比較、チェックポイントへの復元が可能。

## 目的・背景

- Blender 5.2.2をベースにしたフォーク。アーティストが創作上の判断を担い、反復的な技術作業をエージェントに任せる設計。

## 依存関係

- モデル接続にはAnthropicまたはOpenAI互換プロバイダーのAPIキー、ローカルモデル（Ollama、LM Studio、llama.cpp、vLLMなど）、Loopcutのホスト型モデルの選択肢がある。

## 実行条件

- 配布ビルドはmacOS Apple siliconとWindows 64-bit向け。READMEでは未署名とされる。ホスト型モデルはアプリ内サインインが必要。ソースビルドではBlenderのライブラリ取得とNinjaを使用する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからOSに合うビルドを取得してインストールする。初回起動時にBlender 5.2の設定を取り込むかStart Freshを選ぶ。モデル接続を設定し、パネルに「Rename everything after what it is, put the lights in their own collection」などと入力する。READMEでは各ステップのコードは既定で承認を待つと説明されている。

## 変更履歴

- 2026-12-22: 初回登録
