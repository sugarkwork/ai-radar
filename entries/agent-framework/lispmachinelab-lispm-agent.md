---
name: "LispM Agent"
genre: "agent-framework"
url: "https://github.com/LispMachineLab/lispm-agent"
repo: "LispMachineLab/lispm-agent"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順の実用性と再現性は独立確認していない。"
stars: 83
forks: 11
open_issues: 3
size_kb: 42472
language: "Emacs Lisp"
created: "2026-10-12"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135379460396650688"]
fetched_at: "2026-12-23T01:32:24.910067+00:00"
---

# LispM Agent

## 出来ること

- 公式READMEによると、Emacs内でAIエージェントを動かし、Org文書を会話とモデルのコンテキストに使い、Elisp関数をツールとして扱う。承認はTODO状態、メモリはGit管理下のOrgファイルで管理し、フックによる起動やエージェント間の委任にも対応すると説明されている。

## 目的・背景

- READMEは、エディターとシステムを一体として扱ったLisp Machineの考え方を由来として挙げ、Emacsの中でエージェントを動かす設計を説明している。

## 依存関係

- README記載の依存関係はEmacs 30.1以降、curl、MELPA上のmcp.elとEat、およびGitから導入するLispM UIとLispM Auth。モデルはOpenAI Chat CompletionsまたはAnthropic Messages形式のエンドポイントを使う。

## 実行条件

- READMEでは、Emacs環境にOPENAI_API_KEYまたはANTHROPIC_API_KEYを設定するか、LispMの設定でバックエンドを追加するとしている。対応OSはREADMEの該当箇所に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: Emacs Lisp設定にMELPAを追加し、use-packageでlispm-ui、lispm-auth、lispmをGitから導入する。例は `(use-package lispm-ui :vc (:url "https://github.com/LispMachineLab/lispm-ui" :rev :newest))`、`(use-package lispm-auth :vc (:url "https://github.com/LispMachineLab/lispm-auth" :rev :newest))`、`(use-package lispm :vc (:url "https://github.com/LispMachineLab/lispm-agent" :rev :newest) :config (lispm-mode-line-mode 1))`。導入後、`M-x lispm`で現在のプロジェクトにエージェントを起動し、`λ >>`プロンプトに入力してRETを押す。

## 変更履歴

- 2026-12-23: 初回登録
