---
name: "Inside an AI model"
genre: "article"
url: "https://github.com/karankulshrestha/-Inside-an-ai-model"
repo: "karankulshrestha/-Inside-an-ai-model"
license: "unknown"
stars: 1
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 29729
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137419108388053420"]
fetched_at: "2026-12-28T12:02:01.588046+00:00"
---

# Inside an AI model

## 出来ること

- LLMの構築工程を、データ収集から継続的改善まで14のステーションで学べる。各ステーションに3Dシーン、段階的な説明、用語集、短い演習がある。自分の文のトークン分割、簡単なモデルへの単語学習、モデルのメモリ必要量の確認を試せる。画面操作はマウスで視点移動、ドラッグで回転、スクロールまたはピンチでズーム。クリックでオブジェクトの解説を開く。

## 目的・背景

- 言語モデルがどのように作られ、質問に回答するかを、事前知識のない人にも説明する無料の教育用サイト。READMEによると、例にはDeepSeekを用い、DeepSeekの開発者が公開した学習方法の報告を参照している。一部の数値は教育目的で簡略化され、その箇所ではサイト上に明記されるとのこと。プロジェクトはDeepSeekと無関係とREADMEに記載。

## 依存関係

- React、Three.js、TypeScriptを使用。説明データは`src/data/content.ts`、3Dステージは`src/three/stages`にあるとREADMEに記載。

## 実行条件

- ローカル実行にはNode.js 22.12以上が必要。READMEの手順はリポジトリをcloneし、`npm install`、`npm run dev`を実行する。サイトの公開URLはREADMEに記載。

対応言語: READMEはサイトの説明文やUIについて対応自然言語を明記していない。README自体は英語。サイト上の自然言語対応は不明。（出典: https://github.com/karankulshrestha/-Inside-an-ai-model）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の公開サイトを開き、左右矢印キーでステーションを切り替える。各ステーションでシーンを見回し、オブジェクトをクリックして解説を読む。演習はステーションごとに試す。用語集はG、マップはM、説明表示の切り替えはN、視点リセットはV、停止はSpace。

## 変更履歴

- 2026-12-28: 初回登録
