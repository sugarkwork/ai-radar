---
name: "Bambu Studio AI"
genre: "other"
url: "https://github.com/heyixuan2/bambu-studio-ai"
repo: "heyixuan2/bambu-studio-ai"
stars: 361
forks: 23
open_issues: 1
size_kb: 1847
language: "Python"
created: "2026-03-02"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136061973838057488"]
fetched_at: "2026-12-25T00:56:42.608532+00:00"
---

# Bambu Studio AI

## 出来ること

- 作者によると、MakerWorld・Printablesでのモデル検索、Meshy・Tripo・Rodinによる3D生成、寸法指定のCAD作成、メッシュの印刷適性チェック、AMS向け多色化、プリンター状態の監視に対応する。印刷開始は利用者がBambu Studioで操作する。

## 目的・背景

- 3D印刷のモデル調達から造形準備、確認、監視までをAgent Skillsで支援する。精密部品には寸法指定CAD、造形物には検索や生成を使い分ける設計。

## 依存関係

- Pythonパッケージはrequirements.txtで導入する。READMEはAI生成サービスとしてMeshy、Tripo、Hyper3D Rodinを挙げる。プリンター監視にはネットワーク接続が必要と説明している。

## 実行条件

- READMEではPython 3.10以上を指定。Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilotなどとの利用を案内する。多色テクスチャ付きGLBについてBambu Studio 2.7以上と記載。OSの対応範囲は取得済みREADME部分では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add heyixuan2/bambu-studio-ai` でSkillを追加する。
2. Skillフォルダーで `python3 -m pip install -r requirements.txt` を実行する。
3. `python3 scripts/doctor.py` で依存関係を確認する。
4. Agentにモデル検索や寸法指定の部品作成を依頼する。監視を使う場合は「set up my Bambu printer」と依頼する。

## 変更履歴

- 2026-12-25: 初回登録
