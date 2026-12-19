---
name: "Metrocity"
genre: "other"
url: "https://github.com/Itz-Agasta/metrocity"
repo: "Itz-Agasta/metrocity"
license: "MIT"
stars: 78
language: "Rust"
created: "2026-06-09"
updated: "2026-11-08"
forks: 6
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 3260
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/dextune/status/2121943804353892687"]
fetched_at: "2026-12-19T00:14:57.025573+00:00"
---

# Metrocity

## 出来ること

- 公式READMEによると、Linuxのアイドル状態のシェルでアニメーション付きピクセルアートのシーンを表示する端末用スクリーンセーバー。city、cafe、meadow、sakura、harborのシーンから選択または起動ごとにランダム選択ができ、天候やテーマも設定できる。Kitty Graphics Protocol対応端末（kitty、WezTerm、Ghostty）ではピクセルスプライトを表示し、それ以外の端末ではスプライトなしでシーンを描画すると説明されている。

## 目的・背景

- READMEでは、シェルのアイドル時間に端末上でアニメーションシーンを表示し、キー入力で終了してシェルに戻るスクリーンセーバーとして紹介されている。

## 依存関係

- READMEはRust、Ratatui、Crossterm、Kitty Graphics Protocolを使用技術として挙げる。また、リリースバイナリは実行時依存関係なしと記載している。

## 実行条件

- README記載の対象OSはLinux。Rust 1.75以降のバッジがあり、ビルドにはRust/Cargoを使う。シェル自動起動の設定例はzsh、bash、fish向け。ピクセルスプライト表示にはKitty Graphics Protocol対応端末が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法では、`cargo install metrocity`でインストールするか、Arch Linuxでは`paru -S metrocity`を使う。すぐ試すには`metrocity`を実行し、キー入力で終了する。アイドル時の自動起動は、READMEの例に従い、zshなら`~/.zshrc`、bashなら`~/.bashrc`、fishなら`~/.config/fish/config.fish`にそれぞれ`metrocity shell-init`を使う設定を追加して、新しいシェルを開くか設定を再読み込みする。シーンを固定する例は`METROCITY_SCENE=cafe`、待ち時間の例は`METROCITY_TIMEOUT=120`。

## 変更履歴

- 2026-12-19: 初回登録
