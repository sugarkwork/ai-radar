---
name: "andrewframes"
genre: "video-gen"
url: "https://github.com/Bndrwe/andrewframes"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できず、ライセンスは不明。性能比較はREADME記載の作者側の測定結果で、独立確認していない。 GitHub APIでライセンスを確認できていません。"
repo: "Bndrwe/andrewframes"
stars: 150
forks: 11
open_issues: 0
size_kb: 78247
language: "Shell"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/bndrw88/status/2134103626369110490"]
fetched_at: "2026-12-20T07:31:03.160625+00:00"
---

# andrewframes

## 出来ること

- READMEによると、`.af`テキストファイルでモーショングラフィックスを記述し、`af check`、`af still`、`af render`などで検査、静止画出力、動画用フレーム出力ができる。映像クリップのトリム、速度変更、クロスフェードや音量指定にも対応すると説明されている。

## 目的・背景

- READMEでは、エージェントが一度に書きやすく、行単位で編集できるフラットなシーン形式を目的としている。README記載の描画機能には、パス、変形、グラデーション、ぼかし、マスク、モーションブラー、粒子、効果音合成などが含まれる。性能・容量の比較値は作者側の説明であり、ここでは独立実測として扱わない。

## 依存関係

- READMEによると、実行バイナリは依存関係なしとされる。動画エンコードはffmpegに渡す手順が示されている。ビルドにはAnthropicのRattleが必要で、`build.sh`はAnTT、Bash、GNUツールを使用し、`build-o3.sh`はRattleコンパイラを使用する。

## 実行条件

- READMEは、Rattleのリポジトリを用意してAnTTをビルドした後に本体をビルドする手順を示す。stage0ビルドの初回は4コア・17 GBメモリ環境で約30分、後続ビルドは約4分とREADMEに記載されている。実行環境のOSや対応アーキテクチャはREADMEの提示内容から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `.af`ファイルを用意し、`af check hello.af`で検査、`af still hello.af 1 f.png`で静止画を出力する。動画化はREADME例のように`af render hello.af | sh -c "$(af ffmpeg hello.af hello.mp4)"`を実行する。クリップ編集では、例として`clip a.mp4 at=0 from=1 to=4.5 fade=0.5`のような行をシーンに記述する。

## 変更履歴

- 2026-12-20: 初回登録
