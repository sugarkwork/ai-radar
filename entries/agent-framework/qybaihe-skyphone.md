---
name: "skyphone"
genre: "agent-framework"
url: "https://github.com/qybaihe/skyphone"
repo: "qybaihe/skyphone"
license: "unknown"
stars: 268
language: "Rust"
created: "2026-12-20"
updated: "2026-12-21"
forks: 60
open_issues: 1
commits_30d: 96
commit_cadence: "daily"
commits_90d: 96
size_kb: 10482
archived: false
flags: ["unverified"]
risk_notes: "READMEはlive Skydive制御に有料ChatGPTプラン（Plus、Pro、ProMax）が必要と記載。READMEにある約2% CPU・17–24 fpsは作者が測定したとする値で、独立実測ではない。利用条件や性能は環境・バージョンにより異なる可能性がある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2135012160220659833"]
fetched_at: "2026-12-21T16:15:00.059402+00:00"
---

# skyphone

## 出来ること

- 公式READMEによると、Android端末・エミュレーターを音声またはテキストで操作し、画面のスクリーンショット、タップ、スワイプ、アプリ起動などを行うRust製CLI。Codex、Claude Code、Cursor向けにAgent SkillとMCPを設定でき、複数端末の同時制御にも対応すると説明されている。READMEは動画をH.264 WebRTCで転送し、約2% CPU・17–24 fpsを作者測定値として記載している。

## 目的・背景

- ChatGPT Skydiveの音声・テキスト操作をAndroid端末に接続し、AIエージェントから端末を操作することを目的とする。READMEではiPhoneにも言及しているが、掲載されているクイックスタート手順はAndroid端末・エミュレーター向け。

## 依存関係

- README記載の前提はadb、USBデバッグを有効にしたAndroid端末またはエミュレーター。ソースからビルドする場合はRust 1.85以上、libopus、pkg-configが必要。macOSではbrewでopus・pkg-config・android-platform-tools、Ubuntu/Debianではpkg-config・libopus-dev・libasound2-dev・libudev-dev・adbを導入する例がある。

## 実行条件

- READMEのクイックスタートは、リリース済みバイナリの利用またはRust 1.85以上でのソースビルドを案内している。Android制御にはadbをPATHに設定する。live Skydive制御には有料ChatGPTプラン（Plus、Pro、ProMax）が必要とREADMEに記載。一方、直接MCPデバイス操作（screenshot、tap、swipe、launch_app）はSkydiveなしで使えるとの説明がある。端末・アカウントは所有または操作許可を得たものに限るようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リリースv0.1.0のOS別バイナリを取得するか、Rust 1.85以上と依存パッケージを用意して `git clone https://github.com/qybaihe/skyphone.git`、`cd skyphone`、`cargo install --path .` を実行する。2. `skyphone login` で認証する。3. `skyphone run` で操作を開始するか、`skyphone up --voice` でセットアップと起動を行う。READMEにはCodexまたはClaude Codeに渡す一文でCLI・Skill/MCPを設定し接続確認する手順も掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
