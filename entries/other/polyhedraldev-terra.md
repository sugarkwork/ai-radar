---
name: "Terra"
genre: "other"
url: "https://github.com/PolyhedralDev/Terra"
repo: "PolyhedralDev/Terra"
license: "MIT"
stars: 837
language: "Java"
created: "2020-09-08"
updated: "2026-11-10"
forks: 178
open_issues: 67
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 43
size_kb: 22054
archived: false
flags: ["unverified"]
risk_notes: "ライセンス欄の取得値はMIT。READMEはAPIとcore addonsをMIT、platform-agnostic implementationsとplatform implementationsをGPL-3.0としているため、利用対象ファイルのライセンスは個別に確認が必要。READMEではベータ版と説明されている。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122480083432857603"]
fetched_at: "2026-12-22T10:00:51.987409+00:00"
---

# Terra

## 出来ること

- Minecraft向けのワールド生成モッディングプラットフォーム。APIと設定システムによるワールド生成のカスタマイズをREADMEが説明している。公式サポート対象はFabric mod loaderとBukkit API（Paper等）。

## 目的・背景

- READMEによると、Terraはワールド生成API、プラットフォーム実装、プラットフォームに依存せずAPIと連携するアドオンローダー、既定の設定を提供するcore addonsで構成される。

## 依存関係

- READMEに利用時の依存関係の詳細は記載されていない。

## 実行条件

- 公式サポート対象はFabric mod loaderおよびBukkit API（Paper等）。READMEではベータ版で、安定しているが機能は未完了とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用ビルドはLinux/macOSで`./gradlew build`、Windowsで`gradlew.bat build`を実行する。特定プラットフォームのみビルドする場合は`gradlew :platforms:<platform>:build`。生成JARは`platforms/<platform>/build/libs`に置かれる。README記載の本番用JAR名はBukkitが`Terra-<version>-shaded.jar`、Fabricが`Terra-<version>-shaded-mapped.jar`。

## 変更履歴

- 2026-12-22: 初回登録
