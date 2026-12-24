---
name: "OpenCore Legacy Patcher"
genre: "other"
url: "https://github.com/dortania/OpenCore-Legacy-Patcher"
flags: ["unverified"]
risk_notes: "READMEでは公式サポート対象をBig SurからTahoeまでとしている。個々のMacの対応状況は異なり、READMEも問題へのサポートを保証していない。導入条件や機種別の手順は公式ガイドで確認すること。 GitHub APIでライセンスを確認できていません。"
repo: "dortania/OpenCore-Legacy-Patcher"
stars: 19370
forks: 2111
open_issues: 22
size_kb: 886226
language: "Python"
created: "2020-11-24"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 14
commits_90d: 88
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2136071390264525232"]
fetched_at: "2026-12-24T14:29:32.781505+00:00"
---

# OpenCore Legacy Patcher

## 出来ること

- 公式READMEによると、対応する未サポートMacでmacOS Big SurからTahoeまでを実行できるようにするプロジェクト。Penryn世代以降のMac、ネイティブOTAシステム更新、対応するWi-FiチップセットでのWPA Wi-FiとPersonal Hotspot、Metalおよび非Metal GPUのグラフィックスアクセラレーションなどを挙げている。

## 目的・背景

- Appleのサポート対象外となったMacに新しいmacOSを導入・利用できるようにし、古い機器の利用を続けることを主な目的としている。READMEは2007年頃の機種も対象になり得ると説明しているが、個別機種の対応を保証するものではない。

## 依存関係

- READMEはPythonベースのプロジェクトで、AcidantheraのOpenCorePkgとLiluを基盤にすると説明している。

## 実行条件

- READMEでは公式サポート対象をmacOS Big SurからTahoeまでとしている。Penryn世代以降のMacをサポート対象として挙げている。既に他のパッチャーでパッチ済みのBig Surは、APFSスナップショットとSIPの整合性問題を理由に利用できず、クリーンインストールまたはアップグレードが必要と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのGetting StartedからOpenCore Legacy Patcher Guideを参照する。READMEは詳細な導入ガイドを案内しているが、機種ごとの具体的な操作手順はこのREADME本文には記載されていない。

## 変更履歴

- 2026-12-24: 初回登録
