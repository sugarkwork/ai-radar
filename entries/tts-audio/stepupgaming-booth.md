---
name: "Booth"
genre: "tts-audio"
url: "https://github.com/stepupgaming/booth"
repo: "stepupgaming/booth"
license: "Apache-2.0"
stars: 29
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-06"
forks: 6
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 71
size_kb: 6374
archived: false
flags: ["unverified"]
risk_notes: "READMEは初回起動時のモデル重みのダウンロードを記載しているが、以降のオフライン利用、アカウント不要、サブスクリプション不要は明記していない。投稿者は中国語での効果を未確認としている。対応言語の公式情報も確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2122618157873385892"]
fetched_at: "2026-12-22T18:00:16.202420+00:00"
---

# Booth

## 出来ること

- テキストを入力して声と雰囲気を選び、音声を生成するデスクトップアプリ。プリセット音声の雰囲気・速度・強さ・話し方の調整、1行あたり複数テイクの生成、行ごとに声や指示を変えるスクリプト生成、許可を得た声の短い音声クリップからのクローン、プリセットを基にした声のデザインに対応するとREADMEは説明している。音声モデルはZONOS3-Mini。

## 目的・背景

- READMEは、Boothを無料・オープンソースのテキスト読み上げアプリとして説明し、入力した内容は利用者のコンピューターから外に出ないとしている。音声クローンは、自分が所有する声または使用許可を得た声に限るよう案内している。

## 依存関係

- 配布アプリにはCPU向けエンジン（MacではMetal向け）が付属する。モデル重みと、選択した場合のNVIDIAエンジンは初回起動時にダウンロードされる。ソースからビルドする場合はNode 20以降、pnpm、Rust stable、Bun、Tauriの前提条件が必要。

## 実行条件

- Windows 10/11 64-bit。現代的なプロセッサで実行でき、RTX 20以降と最近のドライバーがあればNVIDIA向けエンジンを利用できる。MacはApple Silicon M1以降、macOS 13.3以降（実機未テスト）。Linuxはx86-64、AppImageまたは.deb、CPUのみ（実機未テスト）。モデル用に約1.2 GB、全アドオン導入時は最大9 GBのディスク容量が必要とREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：Windows、Apple Silicon Mac、またはLinux向けの配布物をダウンロードして起動する。初回起動時にモデル重みがダウンロードされる。テキストを入力し、声と雰囲気を選んで生成する。声のクローンを使う場合は、使用許可を得た声の短い音声クリップを使う。

## 変更履歴

- 2026-12-22: 初回登録
