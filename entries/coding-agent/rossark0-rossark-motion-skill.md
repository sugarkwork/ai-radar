---
name: "Rossark Motion Skill"
genre: "coding-agent"
url: "https://github.com/rossark0/rossark-motion-skill"
repo: "rossark0/rossark-motion-skill"
license: "MIT"
stars: 1042
language: "Swift"
created: "2026-10-22"
updated: "2026-10-22"
forks: 89
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 15507
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2120854293003542658"]
fetched_at: "2026-12-12T09:42:47.295416+00:00"
---

# Rossark Motion Skill

## 出来ること

- READMEは、描画したキャラクターや場面などに動きを付けるためのエージェント向けスキルとして説明している。全体を共有する時計、実際の支点を中心とした動き、遅れて追従する部位、止まらないアイドル動作、キーポーズ間の滑らかな動きなどの原則を挙げている。React NativeとSwiftUI向けのエンジンおよび顔パーツのテンプレートも掲載されている。これらはREADMEの説明であり、独立した実機評価ではない。

## 目的・背景

- 作者は、エージェントによるアニメーションでポーズ間の切り替わりや動きの同期などが不自然になりやすい問題を挙げ、描画物を生き生きと動かすための原則・レシピ・作業手順をまとめたと説明している。

## 依存関係

- READMEにはReact NativeおよびSwiftUI向けテンプレートと、動画フレーム抽出・輪郭追跡・色取得用のツールが記載されている。各ツールの依存関係はREADMEだけでは特定できない。

## 実行条件

- README記載のデモ再レンダリング手順はmacOS 14以降を対象とし、Swiftコンパイラとffmpegを使用する。Swiftのターゲット指定はarm64-apple-macos14。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストールコマンドは `npx skills@latest add rossark0/rossark-motion-skill`。デモを再レンダリングする場合は、README記載のSwiftコンパイルコマンドでレンダラーを作成し、`reveal`、`garden`、`chef`、`orbit`のいずれかを指定してフレームを出力した後、ffmpegでMP4に変換する。

## 変更履歴

- 2026-12-12: 初回登録
