---
name: "ix68k Issue #14: CRTモードによるスプライト領域のバスエラー差異"
genre: "article"
url: "https://github.com/TerukiYamaguchi/ix68k/issues/14"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "投稿者の初回測定はix68k v20261128とHuman68k 3.02の環境による報告。作者は純正XVI IPLROM、68000、Human68k 3.02などで修正後の挙動を確認したと記載しているが、Windows版と投稿者のHOSHIKUZU v2では未確認。配布版20261128には修正が含まれず、次回リリース予定とされている。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Awed_Urshy/status/2130162767109972268"]
fetched_at: "2027-01-02T03:36:16.546996+00:00"
---

# ix68k Issue #14: CRTモードによるスプライト領域のバスエラー差異

## テーマ

- X68000のCRTモードによってスプライトコントローラ領域（$EB0000–$EB07FF）とPCG／テキスト領域（$EB8000–$EBFFFF）が未デコードになる場合の、CPUアクセス時のバスエラー挙動。

## 著者の主張

- 投稿者は、実機では未デコード領域へのアクセスでバスエラーになる一方、ix68k v20261128では領域が常時マップされていて処理が継続したと報告。再現例としてHuman68k起動後にIOCS _CRTMODでCRTモード18へ切り替え、_SP_INITを呼ぶか$EB0000を読み書きする手順を記載している。投稿者は直接アクセスと_SP_INITを使ったテストの結果も示す。ゲームの起動差については後の調査でOPMアクセス方法が原因だった可能性が高いとしており、バスエラー未実装が原因とは断定していない。

## 裏取り・注意点

- Issue本文はSTUDIO KAMADAのbugsx68k記述を実機側の根拠として参照する。リポジトリ作者はCRTC R20下位5ビットが%1??1?の間に該当領域へのCPUアクセスをバスエラーにする修正をmainへ反映したと記載し、純正XVI IPLROMなどでの確認結果も掲載している。投稿者・作者それぞれの記述を独立した第三者実測とは扱わない。作者によればWindows版とHOSHIKUZU v2は未確認で、配布版20261128には修正が含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Issue #14（投稿者の再現手順・測定結果、作者の修正と確認結果）](https://github.com/TerukiYamaguchi/ix68k/issues/14)
[ix68k README（動作条件・ライセンス等）](https://github.com/TerukiYamaguchi/ix68k)

## 変更履歴

- 2027-01-02: 初回登録
