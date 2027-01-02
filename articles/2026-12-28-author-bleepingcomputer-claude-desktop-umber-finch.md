---
name: "BleepingComputer: Claude DesktopのUmber Finch端末確認機能に関する調査報道"
genre: "article"
url: "https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "153件の照会と136項目の報告は調査者による解析・オフライン実行の報告で、実際の利用者から収集された値の全容を示すものではない。Anthropicは有効化対象アカウント数や情報の保管期間を記事公開時点で明らかにしていない。研究者の報告とAnthropic技術スタッフの説明は、独立した実機検証済みの事実と区別すること。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137747625315311932"]
fetched_at: "2027-01-02T00:34:32.217059+00:00"
---

# BleepingComputer: Claude DesktopのUmber Finch端末確認機能に関する調査報道

## テーマ

- Claude DesktopのWindows版・macOS版に含まれていたとされる端末確認機能「Umber Finch」と、その無効化・削除に関する調査報道。

## 著者の主張

- BleepingComputerは、調査者Wild VariableがClaude Desktopの解析で153件のシステム照会と136項目の報告を確認したと伝えている。記事によれば、Addy Osmaniは一部アカウントを対象にしたアクセス転売・アカウント農場対策の試験だったと説明し、会話は読まず試験は終了したとしている。また、LiteLoaderCCの報告として、公式版20.3155.2ではWindows版とmacOS版からモジュールが削除されたと記載している。

## 裏取り・注意点

- 記事が参照するLiteLoaderCCの技術報告は、Windows版20.3155.1の解析・通信観測・オフライン実行の範囲を説明し、オフライン実行の報告内容が実際にClaudeから送信された内容と同じとは限らないと明記している。報告では、136項目の逐次対応、サーバー側での利用・保存方法、macOSでの同一性などを未解明としている。記事公開時点でAnthropicから有効化対象数への回答はなく、保管期間も不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- BleepingComputer記事: https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
調査者による技術報告（LiteLoaderCC）: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
Anthropic技術スタッフの説明として記事がリンクするX投稿: https://x.com/addyosmani/status/2137276318526148657

## 変更履歴

- 2027-01-02: 初回登録
