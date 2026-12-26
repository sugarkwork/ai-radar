---
name: "FangEngine"
genre: "other"
url: "https://github.com/Amir-BK/FangEngine"
repo: "Amir-BK/FangEngine"
license: "MIT"
stars: 14
language: "Rust"
created: "2026-12-19"
updated: "2026-12-26"
forks: 1
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 108194
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明とビルド・検証条件に基づく登録。実機での動作や再現性は独立確認していない。投稿の「RustまたはRattleで同じコアをビルド」という説明には条件があり、Windows版はrustcでビルドされ、Rattleが受け付けないWindows専用ファイルもある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136688459326595402"]
fetched_at: "2026-12-26T22:34:17.965790+00:00"
---

# FangEngine

## 出来ること

- READMEによると、シードから地形、湖、道路網につながった町、山脈、飛行場などを生成する3Dゲームエンジン。徒歩・運転・飛行で探索でき、近距離の実ジオメトリと遠距離のレイマーチング地形を組み合わせる。テクスチャファイルなしで、シェーダーによる表面模様、影、植生、天候などを描画すると説明されている。

## 目的・背景

- READMEは、RustとRattleの両方に関係するゲームエンジンとして説明している。大部分のRust方言のソースは両コンパイラが受け付ける一方、Windowsプログラムはrustcでビルドされる。Rattleによるメモリ安全性の証明対象と対象外もREADMEに明記されている。

## 依存関係

- READMEにはVulkanバックエンド、シェーダー、Rattleおよびrustcを使うビルド経路が記載されている。必要な依存パッケージの一覧や各依存のバージョンは、確認できたREADME本文では特定できない。

## 実行条件

- README記載のビルド経路はLinux向けのRattleビルドおよびrustcビルドと、rustcを使うWindows向けVulkanビルド。公式Rattleコンパイラの対象はx86-64 LinuxとREADMEにある。各環境の追加要件や必要なGPU条件は確認できた本文では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README本文には複数のビルドスクリプト名（Linux向けtools/build.sh、tools/build-vk.sh、Windows向けtools/build-vk-win.shなど）が記載されているが、確認できた本文範囲に具体的な実行手順や前提パッケージの全容はない。

## 変更履歴

- 2026-12-26: 初回登録
