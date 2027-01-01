---
name: "Leaked.cxフォーラムのデータベース侵害と閉鎖"
genre: "article"
url: "https://pwn.watch/i/leaked-cx-forum-database-breach-dec-2026"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "侵入に使われた具体的な脆弱性や経路は公表されていない。記事の侵害概要は一次資料と一致するが、個別の追加分析や重大度評価は記事側の記述。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137747581359059223"]
fetched_at: "2027-01-01T17:47:08.927940+00:00"
---

# Leaked.cxフォーラムのデータベース侵害と閉鎖

## テーマ

- 未発表音楽フォーラムLeaked.cxで発生したデータベース侵害、漏えい情報、サービス閉鎖の概要。

## 著者の主張

- pwn.watchは、2026年12月26日から27日にかけて攻撃者がサーバーへ侵入してデータベース全体を複製し、固有メールアドレス327,296件、ユーザー名、IPアドレス、地域情報、bcrypt形式のパスワードハッシュ、会員間の私的メッセージが流出したと記載。運営者がフォーラムを永久閉鎖し、更新を長期間先送りしたことを認めたとも説明している。

## 裏取り・注意点

- Have I Been Pwnedは327,296件の固有メールアドレス、ユーザー名、地域情報、bcrypt形式のパスワードハッシュ、私的メッセージを掲載している。運営者の閉鎖声明も、12月26日から27日に全データベースが複製され、更新の遅れと未解消の弱点があったと述べる。具体的なソフトウェア脆弱性・侵入経路は特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://pwn.watch/i/leaked-cx-forum-database-breach-dec-2026
Have I Been Pwned: https://haveibeenpwned.com/Breach/LeakedCx
運営者の閉鎖声明: https://leaked.cx/

## 変更履歴

- 2027-01-01: 初回登録
