---
name: "MuseBridge"
genre: "coding-agent"
url: "https://github.com/Some1sm/MuseBridge"
repo: "Some1sm/MuseBridge"
license: "unknown"
stars: 7
language: "Python"
created: "2026-09-20"
updated: "2026-09-21"
forks: 4
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 82
archived: false
flags: ["unverified"]
risk_notes: "READMEはファイル削除要求をWindowsのRemove-Item -Recurse -ForceまたはPOSIXのrm -rfに変換すると説明しています。削除対象の検証や確認手順は提示されたREADME部分から確認できません。また「production-grade」などの品質・効果は作者の説明で、独立検証されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138892988046873027"]
fetched_at: "2027-01-01T12:18:17.234584+00:00"
---

# MuseBridge

## 出来ること

- READMEによると、Muse AIへのプロンプト送信と生成状態の監視、生成されたコードやファイル操作・コマンドの抽出を行い、Claude Code向けのtool_useイベントに変換します。Cursor、Aider、Continue向けのOpenAI互換エンドポイントも案内されています。これらはREADMEに記載された機能で、独立した動作確認は未実施です。

## 目的・背景

- READMEは、Muse AIをClaude Code、Cursor、ローカルのコーディングツールから利用するためのローカルブリッジとして説明しています。作者は、Claude CodeからMuseのウェブ画面をPlaywright経由で操作し、生成内容をローカルの作業環境で使う構成を提示しています。

## 依存関係

- README記載の導入要件はPython 3.10以上、Git、PlaywrightとChromium、Claude Code CLIです。

## 実行条件

- READMEはMuse / Metaアカウントでのブラウザーへのログインを案内し、認証状態をstorage_state.jsonとbridge_config.jsonに保存すると説明しています。OSについてはWindowsとPOSIXの削除コマンド例があり、WindowsではPowerShell、POSIXではBashを使うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、`pip install playwright`と`playwright install chromium`を実行、`python muse_bridge.py login`でログインとセレクター検出を行い、Muse側のSOUL.mdとMEMORY.mdを設定してから`python switch_provider.py muse`でClaude Codeの接続先を切り替え、ブリッジを起動する流れです。READMEでは環境変数を使う代替設定も案内されています。

## 変更履歴

- 2027-01-01: 初回登録
