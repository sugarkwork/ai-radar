---
name: "Nukeプラグイン nuke-hevc-reader：Windows の Nuke 15.1〜17.1 で H.265（HEVC）の動画を標準の Read ノードから開く（MIT）"
genre: "article"
url: "https://vfx-desk.com/articles/nuke-hevc-reader"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135252129493422084"]
fetched_at: "2026-12-23T22:31:02.912846+00:00"
---

# Nukeプラグイン nuke-hevc-reader：Windows の Nuke 15.1〜17.1 で H.265（HEVC）の動画を標準の Read ノードから開く（MIT）

## テーマ

- Windows版NukeでスマホやカメラのH.265素材を扱う手順を紹介。記事では、15.1・17.0・17.1は元ファイルを直接読み、16.0は同じフォルダにProRes 4444の複製を作ってReadノードの参照先を切り替えると説明している。

## 著者の主張

- 記事はREADMEとリリース説明を基に、MP4・MOV・M4Vの読み込み、Nuke同梱のFFmpegライブラリの利用、外部FFmpegの追加インストールが不要であることを紹介している。導入手順は、ReleasesからWindows x64用ZIPを取得し、展開したnuke-hevc-readerフォルダを%USERPROFILE%\.nukeに配置、init.pyに nuke.pluginAddPath("./nuke-hevc-reader") を追加してNukeを再起動するというもの。16.0では変換先への書き込み権限と空き容量が必要で、変換完了後にスクリプトを保存する。

## 裏取り・注意点

- 公式READMEで対応形式、Windows x64、版別の読み込み方式、導入手順、外部FFmpeg不要という説明を確認した。LICENSEはMIT。READMEでは音声・アルファ非対応、直接読み込み時のフレーム数情報の必要性、長いクリップの逆方向シークの遅さを明記している。16.0v7のBT.2020 HDRには色・輝度のずれが生じる場合がある。記事が紹介するスモークテストの結果は配布者の報告。記事もNukeでの実行は行っていない。unverified。実用性・再現性は独立に未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 元記事 https://vfx-desk.com/articles/nuke-hevc-reader
公式README https://github.com/pushkarev-alexandr/nuke-hevc-reader#readme
LICENSE https://github.com/pushkarev-alexandr/nuke-hevc-reader/blob/main/LICENSE

## 変更履歴

- 2026-12-23: 初回登録
