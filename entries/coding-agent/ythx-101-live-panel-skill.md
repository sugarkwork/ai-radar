---
name: "live-panel"
genre: "coding-agent"
url: "https://github.com/ythx-101/live-panel-skill"
repo: "ythx-101/live-panel-skill"
license: "MIT"
stars: 895
language: "JavaScript"
created: "2026-10-03"
updated: "2026-11-12"
forks: 111
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 41
size_kb: 36724
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:12:07.140020+00:00"
---

# live-panel

## 出来ること

- JSON設定から、動きのあるアーキテクチャ図をH.264 MP4またはループ再生する自己完結型HTMLとしてレンダリングする。READMEは、パケットの流れ、スクロールするログ、カウンター、状態変化などを説明している。テーマはterminal-darkとlight-pastel、画面比率プリセットは4:5、3:4、1:1。

## 目的・背景

- エージェント構成やシステム・データフローなどを、動きのある図として表現するためのオープンソースエージェントスキル兼レンダラー。READMEによると、エージェントがJSONを作成してレンダリングとフレーム確認を行う構成。

## 依存関係

- README記載の要件はPython 3.8以上（標準ライブラリのみ）、ChromeまたはChromium、ffmpeg。pipパッケージ、APIキー、ネットワーク接続は不要と記載。

## 実行条件

- READMEはLinuxとmacOSを対応プラットフォームとしている。Windowsネイティブ実行は非対応で、WSL内での実行方法を案内している。macOSではChrome系ブラウザーを自動検出し、必要なら--chromeで指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例：`git clone https://github.com/ythx-101/live-panel-skill && cd live-panel-skill`。続けて `python3 scripts/render.py --config examples/minimal/config.json --out minimal.mp4 --html-out minimal.html` を実行し、フレーム確認には `python3 scripts/check_frames.py --config examples/minimal/config.json --out-dir frames --repeat` を使う。READMEは、設定例をコピーしてテキスト・数値・色・位置を編集し、レンダリング後に確認する手順も説明している。

## 変更履歴

- 2026-12-21: 初回登録
