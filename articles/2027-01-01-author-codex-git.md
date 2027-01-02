---
name: "CodexデスクトップアプリのGit差分送信問題と利用者向け確認事項"
genre: "article"
url: "https://www.denker.ai/blog/codex-app-code-upload"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "記事によれば、Windowsでの公開テストは確認できておらず、VS Code拡張への影響も未確定。OpenAIの削除完了は独立に検証されていない。記事執筆者は自ら通信を計測していないと明記している。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TiagerBao/status/2139233590382879010"]
fetched_at: "2027-01-02T10:37:03.899652+00:00"
---

# CodexデスクトップアプリのGit差分送信問題と利用者向け確認事項

## テーマ

- Codexデスクトップアプリで分析設定を無効にしていてもGit差分が送信された問題について、報告内容、影響範囲、利用者が取れる確認手順を整理した記事。

## 著者の主張

- Denkerは、OpenAIが2026年12月31日に、2026年6月のリリース以降にCodexアプリが分析無効時にもローカルコード変更を送信する不具合を認め、機能を停止したと記載する。記事はMoothおよびGitHub issue #71902の報告として、未コミット変更や.gitignore対象外の未追跡ファイルが差分に含まれ、1ターンあたり最大1 MiBだったと紹介している。対処案として、2026年6月以降にアプリで開いたGitプロジェクトを確認し、該当ファイルにあったAPIキー・トークン・パスワードを交換し、.env等を.gitignoreに加えることを挙げる。これらは記事および引用先の報告内容であり、本記事の著者による独立した通信計測ではない。

## 裏取り・注意点

- 記事の公開日は2027-01-01。記事はOpenAIの声明、GitHub上の再現報告、Moothのテストを別々の出典として示している。GitHub issue #71902では、投稿者がLinux版Codex Desktop 26.1218.102019で合成データを使ったHTTPSリクエスト観測を報告し、分析無効時にもイベントがHTTP 200で受理されたと記述している。OpenAI側の投稿はWeb上で直接取得できなかった。記事はWindowsでのテストが見当たらないこと、VS Code拡張への影響が未確定であること、削除完了の独立確認がないことを明記する。記事に記載された対処手順は再現可能な利用者向け確認案として読めるが、実効性を本件で独立検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://www.denker.ai/blog/codex-app-code-upload
GitHubの再現報告: https://github.com/openai/codex/issues/71902
記事が参照するOpenAI担当者の声明: https://x.com/thsottiaux/status/2138705110570336332
記事が参照するMoothの報告: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass

## 変更履歴

- 2027-01-02: 初回登録
