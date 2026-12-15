---
name: "LongCat-2.5"
genre: "other"
url: "https://huggingface.co/meituan-longcat/LongCat-2.5"
model: "meituan-longcat/LongCat-2.5"
license: "mit"
flags: ["unverified"]
risk_notes: "ローカル推論に必要な具体的ハードウェア仕様、完全な実行環境と依存バージョンはモデルカードから確定できない。評価値はカード記載の提供者による結果であり、独立検証ではない。"
downloads: 4942
likes: 142
created: "2026-11-04"
updated: "2026-11-10"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2119810010415018299"]
fetched_at: "2026-12-15T08:38:17Z"
---

# LongCat-2.5

## 出来ること

- 配布者のモデルカードは、視覚理解とエージェント型コーディングを統合したネイティブマルチモーダルMoEモデルと説明し、複雑なコードベース開発、プロジェクト構築、創作デザイン、3Dタスクを用途として挙げている。これらは提供者の説明であり、個別用途の品質を独立に確認したものではない。

## 目的・背景

- モデルカードによると、LongCat-2.5は長期タスク向けエージェントモデルとして公開され、総パラメータ数1.6兆、トークンごとの活性パラメータ約480億。カードの評価表では、アスタリスクなしの値は社内測定で参考値とされている。

## 収録ファイル

- 対象モデルリポジトリにはREADME.md、LICENSE、設定ファイル、チャットテンプレート等がある。ページ表示上のモデルサイズは1.8T params、テンソル型はBF16およびF32、重みの総容量は約3.56 TB。

## 実行条件

- モデルカードにはOpenAI Pythonクライアントを使ったチャット補完例が掲載され、thinkingモード、画像入力、ツール呼び出しを扱っている。NPU展開先としてSGLang-FluentLLMを案内。ローカル実行の具体的なハードウェア要件、全依存関係、対応OSは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カードの例ではOpenAIクライアントのchat.completions.createにmodel名、messages、toolsを渡し、extra_body.chat_template_kwargsでenable_thinking=Trueとsave_history_reasoning_content=Trueを設定する。thinkingを無効にする例ではenable_thinking=Falseを指定。API接続先などクライアント初期化の全条件は掲載例だけでは特定できない。

## 変更履歴

- 2026-12-15: 初回登録
