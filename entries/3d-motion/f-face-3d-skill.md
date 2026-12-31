---
name: "face-3d-skill"
genre: "3d-motion"
url: "https://github.com/f/face-3d-skill"
repo: "f/face-3d-skill"
license: "MIT"
stars: 218
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
forks: 18
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3631
archived: false
flags: ["unverified"]
risk_notes: "READMEによると動作確認は短髪・直毛・ひげなしの成人1人のみ。長髪、巻き毛、ひげ、濃い肌などは未検証で、長髪・編み込み・頭部覆いは概略表現または省略の場合がある。LinuxとWSL上のWindowsも未検証。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138153120811163657"]
fetched_at: "2026-12-31T07:05:12.125794+00:00"
---

# face-3d-skill

## 出来ること

- Claude Code向けのskill。顔の動画から本人の形状、肌、目、髪、表情を持つ動く3D頭部を作り、オフラインで動作するブラウザページを出力する。表情選択や顔・目・口・髪・肌・照明・カメラの調整ができる。任意でマテリアル、表情shape keys、簡単な操作機能を含むBlenderファイルも作成する。READMEは例として13本の動画と5枚の写真から作った頭部を紹介し、初回は2本の動画から開始できるとしている。

## 目的・背景

- 作者は、顔の複数視点・表情動画を使い、見えている情報に基づいて頭部形状を調整しながら、ブラウザ表示やBlenderファイルを作る手順をClaude Code用skillとしてまとめている。動画で確認できない部分は推測として明示する設計。用途は画面上の likeness であり、READMEは計測・医療・本人確認用途に使わないよう記載している。

## 依存関係

- Claude Codeが必要。READMEに記載されたプログラムはffmpeg、Python 3.10〜3.12、Pythonパッケージ、MediaPipeモデル2種、ICT face modelを使用する。ブラウザ確認にはChromeまたはEdge、Blenderファイル出力にはBlenderが必要。Cコンパイラがあれば使用する。skillは`~/.cache/face-3d`に専用Python環境を作成する。

## 実行条件

- README記載ではApple silicon搭載Macでテスト済み。Linuxは未テスト、WindowsはWSL内のみを想定し未テスト。メモリ16 GB、空き容量8 GB、作成中は1人あたり3〜4 GBを目安としている。初回のダウンロードは約280 MB。Blenderは5.3でテストし、4.2以降向けと記載。ブラウザページはPC・スマートフォン向けだが、実機スマートフォンでは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/f/face-3d-skill ~/.claude/skills/face-3d`で取得する。2. 空の作業フォルダでClaude Codeを起動し、`/face-3d`を実行する。3. 案内に従い、落ち着いた顔を複数角度から撮る動画と表情動画を渡す。READMEの最小例は合計約2分。4. ダウンロード確認後に作成を進め、必要なら動画フレームとの比較をもとに修正する。Blenderファイルが必要なら追加で依頼する。詳細な録画手順はREADMEが案内する`references/recording-guide.md`、作成手順は`SKILL.md`と`references/`を参照。

## 変更履歴

- 2026-12-31: 初回登録
