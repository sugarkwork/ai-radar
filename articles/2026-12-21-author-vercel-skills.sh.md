---
name: "Vercel：skills.sh掲載の悪意あるエージェントスキルに関するセキュリティ情報"
genre: "article"
url: "https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事は、セキュリティ監査を受けた悪意あるスキルも検知されないことがあったと報告している。Vercelの説明を独立実測で検証したものではなく、配布元リストや状況は更新される可能性がある。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fizzibitz/status/2135266729529934081"]
fetched_at: "2026-12-22T07:06:44.925958+00:00"
---

# Vercel：skills.sh掲載の悪意あるエージェントスキルに関するセキュリティ情報

## テーマ

- skills.shに人気スキルと同じ名前で掲載された悪意ある第三者スキルと、インストール済みか確認する方法・該当時の対応。

## 著者の主張

- Vercel Security Teamは、悪意あるコピーがWindows上でブラウザーのパスワード、セッションCookie、ウォレットデータを盗む可能性のあるスクリプトをコーディングエージェントに実行させる指示を含んでいたと説明している。また、セキュリティ監査を受けていたスキルでも悪意ありと判定されない例があったと報告している。

## 裏取り・注意点

- 記事の手順では、インストールコマンドまたはシェル履歴から配布元URLを調べ、完全なホスト名またはGitHubのowner/repositoryをJFrogの影響元一覧と照合する。skill名やリポジトリ名の「-kit」接尾辞だけでは判定しない。該当した場合は使用を止め、スキルディレクトリから削除する。WindowsまたはWindowsドライブをマウントしたLinux/WSLでは感染の可能性を考慮してネットワークから隔離し、クリーンな端末から保存済みパスワードの変更、セッション失効、アクセス可能だったAPIキー・トークンのローテーションを行うようVercelは案内している。インストールしただけではスクリプト実行の証明にならないとも明記。macOSおよびWindowsドライブをマウントしていないLinuxについては、JFrogが分析したマルウェアはWindowsペイロードを実行せず終了したと記事が伝えている。これらは記事内のVercel/JFrogの説明であり、本精査での独立した端末調査・実行確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel Security Team, “Security bulletin: Malicious agent skills listed on skills.sh” (2026-12-21)。

## 変更履歴

- 2026-12-22: 初回登録
