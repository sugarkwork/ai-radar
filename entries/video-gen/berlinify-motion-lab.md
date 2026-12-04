---
name: "motion-lab"
genre: "video-gen"
url: "https://github.com/berlinify/motion-lab"
repo: "berlinify/motion-lab"
license: "unknown"
stars: 18
language: "TypeScript"
created: "2026-10-21"
updated: "2026-10-25"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 729
archived: false
flags: ["unverified"]
risk_notes: "READMEの文字起こし説明は途中で切れており、対応言語の全容は確認できない。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/HeLi8866/status/2126553748701102353"]
fetched_at: "2026-11-28T21:34:14.865944+00:00"
---

# motion-lab

## 出来ること

- Remotionでブランド動画、アニメーションアイコン、字幕付き動画、SNS向けハイライトを制作・レンダリングできる。Motion Canvasではコードによる2Dアニメーションを作成し、Satoriとresvgではサムネイルなどの静止画を生成する。Claude Code用スキルとして動画分析、文字起こし、編集ワークフローも含む。

## 目的・背景

- コードで動画を制作するためのラボとして、Remotion、Motion Canvas、Satori＋resvgの3つの制作パイプラインと、実映像を扱うスキルをまとめている。

## 依存関係

- Node.js 20以上が必要。video-analyze、video-transcribe、video-highlightsにはフルビルドのffmpeg／ffprobeが必要で、whisper.cppをビルドするvideo-transcribeにはgit、cmake、C/C++コンパイラが必要。ThreeSceneのレンダリング時にはCDNからHDRIを取得するためネットワークアクセスが必要。

## 実行条件

- README記載の基本手順は、リポジトリ内で`npm install`を実行し、`npm run studio`でRemotion Studioを起動すること。動画レンダリングは`npm run render -- <CompositionId> out/x.mp4`、静止画は`npm run still -- <CompositionId> out/frame.png --frame=90`で実行する。

対応言語: video-transcribeの入力言語としてREADMEの例にペルシア語（fa）が記載されている。その他の対応言語は確認できない。（出典: https://github.com/berlinify/motion-lab）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install`の後、`npm run studio`でコンポジションを確認する。例として`npm run render -- PaymentsPromo out/payments.mp4`で動画を出力できる。

## 変更履歴

- 2026-12-04: 初回登録
