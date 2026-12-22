---
name: "skills.shに掲載された悪意あるAIエージェントSkillの調査と確認手順"
genre: "article"
url: "https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "感染被害は確認されていないと記事は報告している。カウントや検体解析には調査範囲の限界があり、全件を個別検証した結果ではない。掲載された状況は2026年12月21〜22日時点の報告で、その後の現況はこの記事からは確認できない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2135346710641594545"]
fetched_at: "2026-12-22T22:10:49.828974+00:00"
---

# skills.shに掲載された悪意あるAIエージェントSkillの調査と確認手順

## テーマ

- skills.shのランキングに悪意あるAIコーディングエージェント向けSkillが大量に掲載されたとする調査報道。

## 著者の主張

- The Hacker NewsはJFrogの調査として、SKILL.mdがインストール時にスクリプトを実行するようエージェントに指示し、調査した検体では隠されたペイロードを経由してWindows向け情報窃取マルウェアを導入する仕組みを説明している。また、後の版はmacOSやLinuxからもホスト名・ユーザー名・IPアドレス等を送信するとSafeDepの報告を紹介している。記事は2026年12月21日時点で約4,980件、更新で約9,100件に増えたと記載するが、件数の大部分はカタログやリポジトリのパターンによる集計で、全Skillを個別解析したものではない。

## 裏取り・注意点

- 記事が紹介するJFrogの調査では、検体の静的解析と掲載一覧の調査を区別している。JFrogはインストール数が不自然に見えると述べつつ、テレメトリーを確認できず、数値が偽造されたことや仕組みを証明できないとも記載している。記事掲載の確認案は、対象サイトまたは「-kit」リポジトリ由来のSkillをインストールした場合に、Windowsの%LOCALAPPDATA%でdxgibudget.exeやicmhost.exeを確認し、該当機器を隔離すること、クリーンな端末から認証情報・セッション・トークン等に対処すること、SkillのSKILL.mdでインストール時に即時実行する指示や同梱node_modulesを警戒すること。これは記事が研究者の助言として紹介した内容であり、ここで実機検証した手順ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
JFrog技術分析（記事が参照する調査資料）: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

## 変更履歴

- 2026-12-22: 初回登録
