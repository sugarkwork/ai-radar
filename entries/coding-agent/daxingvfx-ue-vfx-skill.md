---
name: "UE VFX Skill"
genre: "coding-agent"
url: "https://github.com/DaxingVFX/UE-VFX-Skill"
repo: "DaxingVFX/UE-VFX-Skill"
license: "MIT"
stars: 77
language: "Python"
created: "2026-12-14"
updated: "2026-12-22"
forks: 8
open_issues: 1
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 2391
archived: false
flags: ["unverified"]
risk_notes: "README は Unreal VFX v4.1.0 を UE 5.9.0 で一度制作・検収したと記載し、使用前に現行エディタのツールとパラメータ確認を求めている。これは他バージョンでの互換性や再現性を保証しない。Astra 14.2 はプレビュー版で、README はピークと消散の手動視点確認が必要としている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2133171741232975935"]
fetched_at: "2026-12-25T21:59:17.154673+00:00"
---

# UE VFX Skill

## 出来ること

- README によると、Unreal Engine Niagara 向けに次の Skill を提供する。Unreal VFX は参考動画の分解、Niagara 特效の制作、Sequencer のカメラ編成、工程変更と完成映像の確認を支援する。Handoff は原画や絵コンテから空間レイヤー、動きのリズム、材質変化を整理し、画面上の根拠と設計上の推論を分ける。Guiyue Free は归玥無料版 v5.7.2 の母材質について、スイッチ、パラメータ、動的チャネルを調べる索引を提供するが、材質アセットは含まない。ArtSkill は一時的に配布停止中。

## 目的・背景

- README は、美術デザインの検討と Unreal 工程での制作・修正を分ける構成を説明している。Handoff でデザイン稿から形状・空間関係・運動・出現・爆発・消散を計画し、その後 Unreal VFX で編集可能な Niagara 特效、材質、Sequencer カメラを制作・確認する想定。作者は主形状と動きを確認してから補助レイヤーを加える手順を紹介している。これらは README に記載された使い方であり、独立した実用性評価ではない。

## 依存関係

- README に記載されたインストール手順は、必要な Skill の ZIP を展開し、`SKILL.md` を含む同名ディレクトリを `$HOME/.agents/skills/` に配置して新しい対話を開始するもの。Unreal Engine 内で制作する場合は、利用する編集器のツールと Niagara パラメータを事前確認するよう README が求めている。具体的な AI エージェント製品や追加依存パッケージの要件は、添付 README では特定されていない。

## 実行条件

- README によれば、現在ダウンロード可能な Unreal VFX、Handoff、Guiyue Free はそれぞれ単独でインストールでき、同一 Skill は複数版を同時に選ばず切替前に旧版をバックアップする。UE 5.9.0（CL 61469031）での一度の制作・検収については Unreal VFX v4.1.0 とともに記載されている。これはチームによる報告であり、他の UE 版や環境での互換性確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README の「ダウンロードとインストール」表から必要な Skill のインストール ZIP を選ぶ。
2. ZIP を展開し、`SKILL.md` を含む同名ディレクトリを `$HOME/.agents/skills/` に配置する。
3. 新しい対話を開始する。複数の Skill は個別に導入できる。
4. Unreal VFX を使う前に UE プロジェクトをバックアップし、変更を許可するアセットとディレクトリを確認する。現在のエディタで使えるツールと Niagara パラメータも確認する。

## 変更履歴

- 2026-12-25: 初回登録
