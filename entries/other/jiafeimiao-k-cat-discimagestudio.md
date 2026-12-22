---
name: "Disc Image Studio"
genre: "other"
url: "https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio"
repo: "JiaFeiMiao-K-Cat/DiscImageStudio"
license: "GPL-3.0"
stars: 12212
language: "C#"
created: "2026-08-23"
updated: "2026-12-20"
forks: 489
open_issues: 195
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 63613
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2122354019452539002"]
fetched_at: "2026-12-22T03:45:13.558531+00:00"
---

# Disc Image Studio

## 出来ること

- CD、DVD、単層ブルーレイの盤面に、画像やSVGをもとに肉眼で見える図案を刻むツール。画像の配置や縮放・回転、抖动、ガンマ、明るさ、グレースケールを調整できる。盤面写真から内外半径とトラックピッチを推定して補正する機能があり、ISO・RAW・WAV+CUEへの出力、または生成しながらの直接書き込みに対応するとREADMEに記載されている。

## 目的・背景

- READMEによると、CD-R、DVD、単層BD-Rの物理形式を踏まえて、盤面に見える画像を生成・記録するプロジェクト。CDImage由来の移植・改変コードを含み、CD盤面描画の考え方も同プロジェクトに影響を受けたと説明されている。

## 依存関係

- Windowsの書き込みにはWindows標準のIMAPI2を使用し、追加ドライバーは不要とREADMEに記載。第三者フォントやコンポーネントには個別のライセンスがあり、詳細はリポジトリのLICENSE-NOTICE.mdとTHIRD-PARTY-NOTICES.txtを参照するよう案内されている。

## 実行条件

- Windows 10 version 2004以降またはWindows 11に対応。Windowsはwin-x64.exe、ARM64はwin-arm64.exeを選び、配布パッケージにはランタイムが含まれる。LinuxとmacOSは実験的なCLI版として案内されており、展開後に`./disc-image-studio --help`で起動する手順が示されている。対応メディアはCD-R/RW、単層DVD±R/RW、単層BD-R/BD-RE（BD-REは予備領域なし）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsではリリースから対応する実行ファイルを入手して起動し、ホーム画面でCD・DVD・ブルーレイと出力先を選ぶ。初回は盤面写真を使うキャリブレーションチュートリアルで内外半径とトラックピッチを校正するか、メディアに合う内蔵プリセットを選択。画像を読み込んで明暗を調整し、プレビューを確認してからイメージを書き出すか直接書き込む。READMEに記載された手順であり、ここでは実機での動作を独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
