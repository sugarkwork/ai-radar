---
name: "Dolly"
genre: "3d-motion"
url: "https://github.com/0xBreadguy/dolly"
repo: "0xBreadguy/dolly"
license: "MIT"
stars: 77
language: "Zig"
created: "2026-12-06"
updated: "2026-12-20"
forks: 2
open_issues: 7
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 10633
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は作者の説明であり、実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/nagi_aiwatch/status/2130900592877088806"]
fetched_at: "2026-12-28T04:40:07.450636+00:00"
---

# Dolly

## 出来ること

- アプリのスクリーンショットや短い画面録画を仮想ディスプレイに配置し、マクロ撮影風の静止画・映像を制作する。READMEでは、浅い被写界深度、RGB LCD/OLEDサブピクセル、ガラスの光沢、ブルーム、カメラに同期するサウンドを挙げている。ネイティブのStudioで手動編集するほか、CLIでレンダリングし、MCP経由でエージェントから操作できると説明されている。

## 目的・背景

- フラットなUI画像を、カメラやレンズ効果を使ったマクロ風の3D製品映像にするためのツール。プロジェクトはstage.jsonと画像フレームを含むフォルダとして保存する構成。

## 依存関係

- ソースビルドではZig 0.17.1が必要。macOSではXcode Command Line Tools、libpng、SDL3、ffmpeg、LinuxではMesa EGL/GLES3、libpng16、zlib、SDL3、ffmpegが必要とREADMEに記載。dolly captureにはNode 26とChromiumまたはChromeが任意で必要。

## 実行条件

- README記載の対応環境はmacOS（OpenGL 4.1 Core + CGL）とLinux（EGL + GLES 3.x）。配布バイナリはApple Silicon macOSとLinux x86_64/aarch64向け。Intel Macはソースビルドとして案内されている。レンダリングはヘッドレス実行にも対応するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install 0xBreadguy/tap/dolly`、またはソースから `zig build -Doptimize=ReleaseFast` で導入。`dolly init demo --scored` でサンプルプロジェクトを作り、`dolly open demo` でStudioを開く。CLIで静止画を出す場合は `dolly render demo --4k --still 0.0 --out demo/out/macro-4k.png`。

## 変更履歴

- 2026-12-28: 初回登録
