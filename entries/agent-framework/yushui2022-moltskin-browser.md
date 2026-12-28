---
name: "Moltskin Browser"
genre: "agent-framework"
url: "https://github.com/yushui2022/Moltskin-Browser"
repo: "yushui2022/Moltskin-Browser"
license: "MIT"
stars: 1366
language: "Python"
created: "2026-10-25"
updated: "2026-12-28"
forks: 247
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 83992
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2137345302117966183"]
fetched_at: "2026-12-28T06:14:52.680540+00:00"
---

# Moltskin Browser

## 出来ること

- 公式READMEは、Chromium 159ベースの分離プロファイル、プロファイルごとのプロキシ設定、AI操作の承認ゲート、moltskin CLI・MCP、Playwright等からのCDP接続を機能として挙げています。これらはREADMEに記載された作者側の説明で、独立した実機検証結果ではありません。

## 目的・背景

- READMEでは、複数アカウントの視覚的な操作と、Antigravity、Claude Code、Codex、Cursor、Playwright向けのプロファイル分離ブラウザーとして説明されています。

## 依存関係

- ソースからの導入手順ではPython 3.12、uv、requirements.txtを使用し、別途プリビルトChromiumカーネルをインストールする手順が記載されています。

## 実行条件

- READMEのダウンロード欄にはmacOS arm64、Windows x64、Linux x86_64向けパッケージが掲載されています。掲載パッケージのバージョンはOSごとに異なります。READMEにはローカルデーモンを127.0.0.1で起動するとあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース導入例は、リポジトリをcloneし、Python 3.12でuv仮想環境を作成、requirements.txtとパッケージを導入した後、`moltskin install`でChromiumカーネルを導入し、`moltskin-browser install-skills --with-mcp`で連携を登録する流れです。最後に`chromium/open_panel.py`を起動します。

## 変更履歴

- 2026-12-28: 初回登録
