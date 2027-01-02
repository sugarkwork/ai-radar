---
name: "Silent Hill PC"
genre: "other"
url: "https://github.com/keklick1337/silent-hill-pc"
repo: "keklick1337/silent-hill-pc"
license: "GPL-3.0"
stars: 1291
language: "C++"
created: "2026-11-23"
updated: "2026-12-29"
forks: 109
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 30876
archived: false
flags: ["unverified"]
risk_notes: "README記載では個人・非商用プロジェクトで、ゲームファイルは同梱されず自身のディスクイメージが必要。対象はNTSC USA v1.1（SLUS-007.07）；PAL版・日本版は未テスト。WindowsはWine上でテストされており、実機Windowsでの報告を求めている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2129941250929270996"]
fetched_at: "2027-01-02T10:07:07.718647+00:00"
---

# Silent Hill PC

## 出来ること

- PlayStation版『Silent Hill』（1999）のゲーム動作を新規実装したエンジン。Windows、Linux、macOS、Androidで動作し、OpenGL 3.3、Vulkan、SDL3 GPUの描画器、画質プリセット、再割り当て可能なキーボード・マウス・コントローラー・タッチ操作、データとsandboxed LuaによるMODを備える。READMEは全43マップがロード・プレイ可能と記載。

## 目的・背景

- READMEによると、エミュレーターでも逆コンパイル版のビルドでもなく、ゲームの挙動を新たに実装した個人・非商用プロジェクト。ゲームファイルは同梱せず、初回起動時に利用者自身のディスクイメージからモデル、テクスチャ、音声、映像、フォントをgamedata/へ取り込む。

## 依存関係

- README記載の実行要件は、Silent Hill NTSC USA v1.1（SLUS-007.07）の自身のディスクイメージと、対応OS。イメージは2352バイトセクターを含む.bin+.cue、.bin単体、raw .iso、またはそれらの.zip。通常の2048バイト.isoは非対応。Linuxはglibc 2.39以上、macOSは13.3以上、AndroidはVulkanが必要。GPUはOpenGL 3.3または新しい描画向けのVulkanに対応するもの。

## 実行条件

- Windows 10/11（64-bit）、Linux（glibc 2.39以上）、macOS 13.3以上、またはVulkan対応Android。空き容量は約2 GB、任意のAIテクスチャアップスケーリング用にさらに最大2 GB。PAL版と日本版ディスクはREADMEで未テストとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ReleasesからOS用ビルドを取得して展開し、ディスクイメージを実行ファイルの隣、または隣接するdata/フォルダーに置いてSilentHillPCを起動する。初回起動で言語と画質を選び、ディスクを一度取り込む。Linuxでビルドする場合はREADME記載の例として `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release`、`cmake --build build` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
