---
name: "SyncJack: SysboxコンテナからDaytonaホストへ至るエスケープの技術解説"
genre: "article"
url: "https://codeant.ai/security-research/syncjack-daytona-sysbox-container-escape"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "Daytona本番環境での侵害範囲や影響、研究者が行った検証は記事の著者による報告であり、独立した実測として確認したものではない。記事はSysbox CE 0.7.2、Sysbox EE 0.7.10、Docker Desktop 4.101.0を修正版として挙げている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ueo0j/status/2137362850893255060"]
fetched_at: "2026-12-28T03:41:24.470314+00:00"
---

# SyncJack: SysboxコンテナからDaytonaホストへ至るエスケープの技術解説

## テーマ

- Sysboxのホスト側rootデーモンsysbox-mgrが行うコンテナデータの同期に関する、シンボリックリンク追跡とdata-rootのパストラバーサルの問題、および著者が説明するDaytonaでの影響。

## 著者の主張

- 著者は、Sysbox CE 0.7.1で2件の問題を再現し、Sysbox CE 0.7.2で修正されたと報告している。また、Daytonaの本番runnerでホストrootに至る経路や、runner資格情報の到達範囲を確認したと述べる。後者の検証結果は記事著者による報告である。

## 裏取り・注意点

- 記事は、sysbox-mgrがroot権限でrsyncを実行する同期処理について、symlinkを介した書き込みと、イメージのdaemon.jsonにあるdata-root値を介したパストラバーサルをコード断片とともに解説する。修正版のバージョン、緩和策、検知案も掲載されている。Daytona本番での影響範囲や著者の検証内容は独立確認していないため、著者の報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- CodeAnt AI Security Research Team, “SyncJack: Root on Daytona, the $1 Billion Agent Cloud” (2026-12-20). https://codeant.ai/security-research/syncjack-daytona-sysbox-container-escape

## 変更履歴

- 2026-12-28: 初回登録
