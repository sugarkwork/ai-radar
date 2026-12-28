---
name: "NeDO Neural Physics for Blender"
genre: "3d-motion"
url: "https://github.com/Ni-zav/nedo-blender"
repo: "Ni-zav/nedo-blender"
license: "unknown"
stars: 345
language: "Python"
created: "2026-12-07"
updated: "2026-12-20"
forks: 27
open_issues: 1
commits_30d: 79
commit_cadence: "daily"
commits_90d: 79
size_kb: 5854
archived: false
flags: ["unverified"]
risk_notes: "独立した実機検証は未確認。READMEではBlender 4.2以降を対象とし、4.2、4.5、5.2 LTS、5.3でテストしたと記載。配布物のGPL-3.0-or-later表記を確認したが、個別リリースの内容や利用条件は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130859799365734438"]
fetched_at: "2026-12-28T06:23:15.955034+00:00"
---

# NeDO Neural Physics for Blender

## 出来ること

- NeDOを統合したBlenderアドオンとして、布とソフトボディの連成シミュレーション、自己衝突、ピンターゲット、ソフトアタッチメントスプリング、頂点グループによる剛性・密度・曲げマップ、ビジュアル tearing を提供するとREADMEに記載。Nパネルから素材・品質プリセットを選び、ビューポートで再生できる。作者はmacOS、Windows、Linux向けネイティブカーネルとNumPyフォールバックも説明している。

## 目的・背景

- 上流NeDO研究をBlenderで利用するための独立したコミュニティ製統合。READMEはNVIDIA、Dalian University of Technology、NeDO原著者との公式な提携・承認・保守関係がないと明記している。

## 依存関係

- READMEでは外部依存なしで動作し、PyTorch、CUDA、Warp、Condaは不要と説明。ネイティブアクセラレータが利用できない場合はNumPyへフォールバックする。

## 実行条件

- Blender 4.2以降。READMEではBlender 4.2、4.5、5.2 LTS、5.3でテストしたと記載。OS別の配布ZIPとしてWindows x64、macOS ARM64、Linux x64を案内し、その他の環境にはNumPy版を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから環境に合う拡張ZIPを取得し、SHA-256をSHA256SUMS.txtと照合する。Blenderの Edit → Preferences → Get Extensions から Install from Disk を選んでZIPを指定し、NeDO Neural Physicsを有効化。3D ViewportのSidebar（N）でNeDOパネルを開く。

## 変更履歴

- 2026-12-28: 初回登録
