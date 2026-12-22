---
name: "Glide"
genre: "agent-framework"
url: "https://github.com/wrong-nebula/glide"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。速度とテスト件数はREADMEの作者報告。配布版は未公証で、更新後にアクセシビリティ・画面収録権限の再許可が必要になる場合がある。"
repo: "wrong-nebula/glide"
stars: 75
forks: 7
open_issues: 0
size_kb: 483
language: "Swift"
created: "2026-12-17"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134973536519528943"]
fetched_at: "2026-12-21T12:29:06.316717+00:00"
---

# Glide

## 出来ること

- 音声・CLI・RaycastからmacOS操作を実行する。ローカル文法、アクセシビリティ、Spotlight、Apple Vision OCRを段階的に利用し、複雑な視覚タスクではモデルに処理を引き継ぐ。操作の取り消し、画面監視、Tailscale経由のiPhone操作も説明されている。

## 目的・背景

- 定型操作を端末内で処理し、直接コマンドでのLLMトークン消費を抑える設計。作者はApple M1の11コマンドでテキスト系中央値10.8 ms、音声PTT 127.5 msと報告している。

## 依存関係

- Swift 6、FluidAudio、CoreML、macOSのAccessibility・Vision・ScreenCaptureKitなどを利用。任意の遠隔操作にはTailscale、Raycast拡張の開発にはnpmを使用する。

## 実行条件

- ソースビルドはmacOS 14以降とSwift 6が必要。Xcode Command Line Toolsで構築可能。配布ZIPはApple Silicon向け。機能によってアクセシビリティ・画面収録などの権限が必要。

対応言語: 既定のParakeet Ultra音声認識は25の欧州言語。phonon2は英語向け。その他のモデルの対応言語一覧は添付READMEでは不明。（出典: https://github.com/wrong-nebula/glide）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、Releasesからarm64 ZIPとSHA256SUMSを取得し、`shasum -a 256 -c SHA256SUMS`で確認する。展開したGlide.appをApplicationsへ配置する。ソース版では`make test`、`make demo`、`make install`の順で利用できる。音声設定は`glide stt-setup ultra`、文字起こしは`glide transcribe sample.wav`。

## 変更履歴

- 2026-12-22: 初回登録
