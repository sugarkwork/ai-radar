---
name: "OpenFX-Misc"
genre: "3d-motion"
url: "https://github.com/NatronGitHub/openfx-misc"
flags: ["unverified"]
risk_notes: "対応状況はホストと配布ビルドに依存する。LinuxのCPU要件やWindows Armの構成差に注意。"
repo: "NatronGitHub/openfx-misc"
stars: 352
forks: 102
open_issues: 20
size_kb: 48785
language: "C++"
created: "2013-10-15"
updated: "2026-12-24"
archived: false
license: "GPL-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:16:48.205832+00:00"
---

# OpenFX-Misc

## 出来ること

- Natronを主対象とするOpenFXプラグイン集。ShadertoyのOpenGL版とOSMesa対応版、DenoiseSharpen、NoOpなどを提供する。NoOpのHost Infoではホストの対応機能を確認できる。

## 目的・背景

- OpenFX対応の映像合成・編集環境でエフェクトを利用するためのプラグイン集。Natronのバイナリ配布には同梱され、他のOpenFXホスト向けにもバイナリが配布されている。

## 依存関係

- Linux版にはglibc 2.34以降、GCC 11以降のシステムlibstdc++、libGL.so.1、libgomp.so.1が必要。その他のライブラリはバンドルに含まれるとREADMEは説明している。

## 実行条件

- Linux x86_64とWindows x64はSSE4.2が必要。macOS配布版はmacOS 14以降。Windows Arm向けにはArm64XとネイティブARM64の配置があり、エミュレーション上のx64ホストではx64版が必要な場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Natronでは同梱版を使用する。他のOpenFXホストではGitHub Releasesから対応OS・CPUの配布物を選び、展開してREADME.txt指定の場所にバンドルをコピーし、ホストを再起動する。全体版と単独版の重複インストールは避け、Shadertoyは一種類だけ配置する。

## 変更履歴

- 2026-12-25: 初回登録
