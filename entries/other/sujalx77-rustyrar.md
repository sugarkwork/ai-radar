---
name: "RustyRAR"
genre: "other"
url: "https://github.com/Sujalx77/Rustyrar"
repo: "Sujalx77/Rustyrar"
license: "MIT"
stars: 744
language: "Rust"
created: "2026-12-20"
updated: "2026-12-24"
forks: 53
open_issues: 8
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 556
archived: false
flags: ["unverified"]
risk_notes: "投稿の「圧縮・解凍の多线程」はREADMEで一律には確認できない。READMEが明記するのは、圧縮・解凍等をUIスレッド外で処理すること、RayonとマルチスレッドZstdの利用。Linux GUIはWindows版Tauriアプリと異なるeframe製ネイティブアプリで、Windows Explorer連携とインストーラー更新はLinuxでは利用できない。広告・ポップアップ・テレメトリなしという記述はREADME上の作者側の説明で、独立監査結果ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2135993520540340684"]
fetched_at: "2026-12-24T14:52:38.462388+00:00"
---

# RustyRAR

## 出来ること

- ZIP、7Z、RAR、TAR、TAR.GZ/TGZ、TAR.ZST/TZST、GZ、ZSTの閲覧・プレビュー・展開に対応し、RAR以外は作成にも対応するとREADMEに記載。ZIP・7ZはAES-256暗号化アーカイブの作成と展開、RARは展開のみ。GUIではアーカイブ内のテキスト、ソースコード、画像、バイナリのプレビュー、ドラッグ＆ドロップ、Windowsの右クリックメニューを提供。CLIも用意されている。圧縮・展開・プレビュー・整合性確認はUIスレッド外で処理し、Pause / ResumeとCancelを備える。READMEが説明するマルチスレッド処理はZstdなど一部の記述に限られ、すべての圧縮・展開処理がマルチスレッドとは確認できない。

## 目的・背景

- READMEはRust製のWindows・Linux向けアーカイブ管理ツールとして説明し、広告、ポップアップ、テレメトリなし、無料・オープンソースと記載している。これらはREADME上のプロジェクト側の説明。

## 依存関係

- README記載の構成は、コアとCLIがRust、Windows GUIがTauri v2・React・TypeScript・Tailwind・shadcn/ui・GSAP。LinuxネイティブGUIは独立したCargo workspaceのeframeアプリ。Linuxビルドにはstable Rust、C/C++ toolchain、pkg-config、bzip2とxkbcommonの開発ファイルが必要。

## 実行条件

- READMEはWindows 10/11を対象とし、WindowsのソースビルドにはRust stableとNode.jsが必要、インストーラー作成にはNSIS 3.xが任意で必要と説明。LinuxネイティブGUIの実行にはOpenGLドライバーとファイル選択バックエンド付きxdg-desktop-portalが必要。LinuxではWindows Explorer連携とWindowsインストーラーの更新機能は利用不可。READMEのダウンロード表に記載されたバイナリはWindows x64向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsのソースビルドはREADMEの手順に従い、desktopでnpm install、npm run buildを実行後、リポジトリルートでcargo test --workspace、cargo build --release -p rustyrar-cli -p rustyrar-desktopを実行する。Linux GUIはリポジトリルートから cargo build --release --locked --manifest-path crates/rustyrar-native/Cargo.toml でビルドできる。CLI例: rustyrar.exe list bundle.zip、rustyrar.exe extract bundle.7z --to-folder。

## 変更履歴

- 2026-12-24: 初回登録
