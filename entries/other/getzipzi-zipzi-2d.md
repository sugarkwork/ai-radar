---
name: "Zipzi 2D"
genre: "other"
url: "https://github.com/getzipzi/zipzi-2d"
repo: "getzipzi/zipzi-2d"
license: "GPL-3.0"
stars: 302
language: "Rust"
created: "2026-10-24"
updated: "2026-12-25"
forks: 31
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 65212
archived: false
flags: ["unverified"]
risk_notes: "Alpha版。READMEはEditorコンポーネントをGPL-3.0-only、SDKコンポーネントをMITと区別しているため、用途に応じたライセンス範囲の確認が必要。Live2D関連の第三者素材・ソフトウェアには別途規約が適用される。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131207343207842090"]
fetched_at: "2026-12-27T21:28:32.912169+00:00"
---

# Zipzi 2D

## 出来ること

- macOS・Windows向けの2Dモデリング・アニメーション用デスクトップエディター。メッシュ、パラメーター、デフォーマー、BlendShape、スケルトンリグを編集でき、エディター内で動き・表情・ポーズ・物理をプレビューできる。PSDのインポート、Live2D Cubismランタイムパッケージのインポート・エクスポート、Spine JSONまたはバイナリのインポートとJSONエクスポートに対応。形式・版ごとに対応範囲が異なる。

## 目的・背景

- エディターとPython SDKを通じて、利用者とAIエージェントが同じ開いたモデルを編集し、共有Undo履歴を使えるようにする。

## 依存関係

- Python SDKのクイックスタートはCPython 3.14の仮想環境を指定。開発環境はRust 1.100.1以降、uv 0.10.7以降、CPython 3.14。

## 実行条件

- 対応OSはmacOSとWindows。READMEはAlpha版とし、利用可能なビルドはリリースノートで確認するよう案内している。エディター接続用Python SDKは `python -m pip install --pre zipzi`、ローカルRuntime用は `python -m pip install --pre zipzi-native` で導入し、それぞれ `zipzi.connect()` / `zipzi.local()` から開始する。

対応言語: README has English, Simplified Chinese, and Japanese versions; these are documentation languages, not a stated list of natural languages supported by editor or SDK functionality.（出典: https://github.com/getzipzi/zipzi-2d）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CPython 3.14の仮想環境を用意し、エディター接続なら `python -m pip install --pre zipzi` の後に `zipzi.connect()`、ローカルRuntimeなら `python -m pip install --pre zipzi-native` の後に `zipzi.local()` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
