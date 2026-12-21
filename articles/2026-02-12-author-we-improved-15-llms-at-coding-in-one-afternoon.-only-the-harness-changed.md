---
name: "We improved 15 LLMs at coding in one afternoon. Only the harness changed."
genre: "article"
url: "https://stencil.so/blog/the-harness-problem"
published: "2026-02-12"
flags: ["unverified"]
risk_notes: "性能値は著者が報告したベンチマーク結果で、独立した再現確認はない。記事の方法はReactから生成した180件の機械的な編集課題を用いるもので、実際の開発作業全般への効果は確認されていない。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/TiagerBao/status/2134625057444159798"]
fetched_at: "2026-12-21T01:52:47.909630+00:00"
---

# We improved 15 LLMs at coding in one afternoon. Only the harness changed.

## テーマ

- コーディングエージェントの編集ツール形式が、モデルのコード編集成功率や出力トークン数に与える影響。

## 著者の主張

- 著者は、各行に短い内容ハッシュを付け、編集時に行番号とハッシュで対象を指定するHashlineを説明している。記事によれば、ファイルが読み取り後に変わってハッシュが一致しない場合は編集を拒否する設計。著者のベンチマーク報告では、16モデル中14モデルでHashlineが従来のPatch形式を上回り、Grok Code Fast 1は6.7%から68.3%になったという。これらは著者による結果の記述であり、独立実測ではない。

## 裏取り・注意点

- 記事は、Reactコードベースからランダムなファイルを選び、逆操作を想定できる変更をバグとして加え、英語の課題説明を生成したとする。各課題を3回実行し、各回180課題、新規エージェントセッション、read/edit/write等の4ツールを使い、終了後に元ファイルとの差を比較したとのこと。記事には具体的な手順と方法の説明がある一方、課題は機械的な変更を中心とし、報告値の独立再現や一般的な実開発タスクでの効果は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Can Bölük, “We improved 15 LLMs at coding in one afternoon. Only the harness changed.”（Stencil、2026-02-12）。https://stencil.so/blog/the-harness-problem

## 変更履歴

- 2026-12-21: 初回登録
