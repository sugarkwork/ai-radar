---
name: "NeuralSplice"
genre: "model-serving"
url: "https://github.com/joshuaswarren/neuralsplice"
flags: ["unverified"]
risk_notes: "高速化率と実機対応状況は作者の報告。独立した実測は未確認。Windowsの常駐サービスは計画段階とREADMEに記載。"
repo: "joshuaswarren/neuralsplice"
stars: 48
forks: 6
open_issues: 0
size_kb: 21772
language: "Python"
created: "2026-12-13"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/JoshuaSWarren/status/2134722922992353757"]
fetched_at: "2026-12-20T22:06:52.055291+00:00"
---

# NeuralSplice

## 出来ること

- READMEによると、稼働中のローカル推論エンジンを検出し、OpenAI互換の単一ポートで公開する。KVキャッシュのエンジン間共有、経路生成、応答トークンの一致検査も提供すると説明されている。

## 目的・背景

- 複数のローカル推論エンジンをまとめて扱い、既存エンジンを変更せずにリクエストを振り分けるための制御基盤。

## 依存関係

- READMEの導入手順ではGit、Python、venv、pipを使用する。Windows手順では配布済みのネイティブ実行ファイルを取得する。ソースからのWindowsビルドにはZig 0.17と記載。

## 実行条件

- READMEはLinux x86_64/ARM64、Apple Silicon macOS、Windows 11を対象としている。利用するエンジンやアクセラレータによって機能が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して移動し、仮想環境を有効化する。`pip install -e ./composer -e ./layer-splice` を実行する。WindowsではREADME記載のネイティブ実行ファイルも配置する。稼働中のエンジンがあれば `splice up` で統合ポートを起動し、`splice status --refresh` と `splice doctor` で状態を確認する。

## 変更履歴

- 2026-12-20: 初回登録
