---
name: "koyori-tts-x68k"
genre: "tts-audio"
url: "https://github.com/niratama/koyori-tts-x68k"
repo: "niratama/koyori-tts-x68k"
license: "unknown"
stars: 3
language: "C"
created: "2026-12-28"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 38
commit_cadence: "daily"
commits_90d: 38
size_kb: 2519
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できません。利用・改変・再配布条件は不明です。README記載の性能値や対応機能は、README上の説明・実測報告として扱い、独立に検証した結果とは区別してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Awed_Urshy/status/2138473115797860706"]
fetched_at: "2026-12-31T10:17:00.930818+00:00"
---

# koyori-tts-x68k

## 出来ること

- READMEによると、SHARP X68000（Human68k）向けにKoyori-TTS ZeroおよびKoyori-TTS Picoを移植した日本語音声合成ポートです。Zero/PicoによるADPCM音声合成、YM2151 FM音源による発声・歌唱、歌唱スコアの再生、ADPCM伴奏やKVID動画との同期再生、漢字かな混じり文の読み上げ機能が記載されています。READMEにはX68000エミュレータXM6でのベンチマーク値もありますが、記載された測定条件・結果は作者側の報告です。

## 目的・背景

- READMEは、Koyori-TTS PicoおよびKoyori-TTS ZeroをX68000向けに移植・最適化した非公式ポートと説明しています。Koyori-TTS作者による公認・保証はないとREADMEに明記されています。

## 依存関係

- READMEには、Koyori-TTS Pico/Zeroを基にしたエンジン、Human68k、MC68000、X68000内蔵YM2151およびOKI MSM6258V ADPCMの利用が記載されています。外部辞書は任意指定でき、READMEはSudachiDict由来と説明しています。

## 実行条件

- README記載の実行環境はSHARP X68000（Human68k）です。ビルド済みバイナリは`bin/`またはGitHub Releasesから入手できるとされています。エミュレータXM6での測定値も記載されています。個別のOS・エミュレータ設定や必要メモリ等の詳細条件は、提示されたREADME本文からは確認できません。

対応言語: 音声合成の入力は日本語。READMEはShift-JISの漢字・かな・英数入力に対応すると説明している。歌唱スコアはShift-JIS、UTF-8、ASCIIのテキスト形式に対応すると記載。（出典: https://github.com/niratama/koyori-tts-x68k）
日本語対応: 日本語音声合成に対応するとREADMEに明記。漢字かな混じり文の入力および読み変換の説明がある。（出典: https://github.com/niratama/koyori-tts-x68k）

## 最短手順

- Human68kのコマンドラインから、たとえば`koyori68k.x -fm 明日は仕事納めです。`でFM音源読み上げ、`koyori68k.x -stream X68000は16MHzです。`でストリーミング読み上げを実行します。歌唱スコアは`koyori68k.x -singfile songs\sakura.txt`のように指定します。これらはREADME掲載の使用例です。

## 変更履歴

- 2026-12-31: 初回登録
