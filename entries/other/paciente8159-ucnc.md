---
name: "µCNC"
genre: "other"
url: "https://github.com/Paciente8159/uCNC"
repo: "Paciente8159/uCNC"
license: "GPL-3.0"
stars: 469
language: "C"
created: "2019-09-14"
updated: "2026-12-28"
forks: 100
open_issues: 13
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 19
size_kb: 63297
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述に基づく登録。実機での動作は独立検証していない。README自身がmasterブランチには中間変更や予期しない不具合があり得るため、最新版リリースの利用を推奨している。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137545317813985318"]
fetched_at: "2026-12-28T23:40:51.373174+00:00"
---

# µCNC

## 出来ること

- 作者のREADMEによると、µCNCはマイコン向けのCNCファームウェアで、Grbl互換プロトコルを使う。MCU、キネマティクス、ツールをHALで分離し、cartesian、coreXY、deltaなどの機械構成に対応する設計で、最大6軸をサポートすると説明されている。READMEは既存のGrbl用ツールやソフトウェアとの互換性も述べている。

## 目的・背景

- READMEでは、GrblのコンパクトさとLinuxCNCの柔軟性・モジュール性を目標に、2019年後半に開発が始まったと説明している。

## 依存関係

- READMEに具体的なビルド依存パッケージやツールチェーンの一覧はない。

## 実行条件

- C（GNU99準拠）で実装され、予測可能なコード実行と割り込み応答が可能なMCU・コンパイラ環境を想定するとREADMEにある。対応するMCUの網羅的な一覧や具体的なビルド条件は、このREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、ハードウェアに合わせた設定をµCNC config builder web toolで生成できる。一部のツールやアドオンモジュール設定はWebツールに含まれず、手動設定が必要な場合がある。

## 変更履歴

- 2026-12-28: 初回登録
