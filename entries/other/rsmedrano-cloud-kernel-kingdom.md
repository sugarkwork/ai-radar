---
name: "Kernel Kingdom"
genre: "other"
url: "https://github.com/rsmedrano-cloud/kernel-kingdom"
repo: "rsmedrano-cloud/kernel-kingdom"
license: "MIT"
stars: 34
language: "Python"
created: "2026-10-29"
updated: "2026-11-04"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 29
size_kb: 4310
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126609543467565498"]
fetched_at: "2027-01-02T09:47:40.225780+00:00"
---

# Kernel Kingdom

## 出来ること

- Linux (Wayland)向けのピクセルアートの等角投影ライブ壁紙・放置型ゲーム。プロセスやシステム負荷を王国の領土、建物、天候などに対応させ、複数モニターに壁紙を表示する。別ウィンドウではズーム、能力の使用、年代記の閲覧ができる。日ごとの物語や国境のタイムラプスも生成できる。

## 目的・背景

- 実際にコンピューター上で起きていることから、島の世界や王国の変化を作り、日誌として記録するデスクトップ体験を提供する。

## 依存関係

- インストールにはディストリビューション側のGTK 4、gtk4-layer-shell、PyGObjectが必要。実験的な動画機能ではKokoro音声を既定で使い、Piperも選択肢として記載されている。年代記の文章生成はollamaまたはOpenAI互換サーバーを設定して利用する。

## 実行条件

- READMEではLinux (Wayland)向けと説明。パッケージ手順はDebian 13以降、Ubuntu 24.04以降（Ubuntu 24.04はgtk4-layer-shellなしのウィンドウのみ）、Fedora 43、Archを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール方法は `curl -fsSL https://raw.githubusercontent.com/rsmedrano-cloud/kernel-kingdom/main/install.sh | bash`。導入後は `kernel-kingdom` で壁紙を起動し、`kernel-kingdom window` で操作ウィンドウを開く。

## 変更履歴

- 2027-01-02: 初回登録
