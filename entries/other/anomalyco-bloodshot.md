---
name: "Bloodshot"
genre: "other"
url: "https://github.com/anomalyco/bloodshot"
repo: "anomalyco/bloodshot"
license: "MIT"
stars: 1209
language: "C"
created: "2026-12-25"
updated: "2026-12-26"
forks: 36
open_issues: 21
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 34077
archived: false
flags: ["unverified"]
risk_notes: "公式READMEは0.1.0の初期段階で、1.0以前は後方互換性がないと記載しています。READMEではmacOS arm64とLinux x86_64向けCLIを案内し、Windows x64はソースビルドで実験的対応としています。機能・描画結果は独立検証していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/shepherd_works/status/2136761499654001033"]
fetched_at: "2026-12-26T10:02:03.360871+00:00"
---

# Bloodshot

## 出来ること

- Bloodで映像をコードとして記述し、3Dモデリングとテクスチャ、パストレーシング、シミュレーションとFX、2Dモーションと合成、編集・書き出し、音声処理を行う構成です。READMEは、各フレームを独立して描画でき、同じ出力になると説明しています。

## 目的・背景

- 複数のアプリを操作する代わりに映像制作をコードで表現する、コードファーストの映像制作スタジオとして紹介されています。OpenCodeやClaude Codeなどのエージェントによる編集可能性は投稿者の説明であり、READMEで個別に確認した事実ではありません。

## 依存関係

- READMEはBlood 0.0.23を対象とし、ソースからのセットアップではBloodツールチェーンを導入します。スタンドアロンCLIは第三者ランタイムライブラリなしと説明されています。

## 実行条件

- 配布CLIはmacOS arm64とLinux x86_64向けです。ソースビルドはmacOS 15以降のApple Silicon、Linux x86_64、実験的なWindows x64を案内しています。Linuxの必要パッケージなど詳細はREADME内のSetup文書を参照する構成です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、セットアップ後に `./scripts/bloodshot setup`、`./scripts/bloodshot build celadon` を実行し、`./target/celadon --still target/cup.png --at f57` で単一フレームを描画します。これはREADME記載の手順で、こちらでの実行確認はしていません。

## 変更履歴

- 2026-12-26: 初回登録
