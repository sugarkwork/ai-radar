---
name: "ComicStudio"
genre: "agent-framework"
url: "https://github.com/CallmeTruong/Comic_Studio"
repo: "CallmeTruong/Comic_Studio"
license: "unknown"
language: "Python"
created: "2026-09-03"
updated: "2026-11-10"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 19357
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者による説明で、独立した実機検証はありません。READMEはWindowsのclone後にcd ComicBookGeneratorを案内しており、リポジトリ名Comic_Studioとのディレクトリ名の不一致があります。利用には別途Stable Diffusion 1.5チェックポイントとOpenAI互換のチャット／ビジョンAPIエンドポイントが必要です。ライセンスは確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 13
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124187584481915139"]
fetched_at: "2026-12-26T15:46:46.945869+00:00"
---

# ComicStudio

## 出来ること

- 短いアイデアから、ストーリー計画、台詞・ストーリーボード作成、Stable Diffusion 1.5によるコマ画像生成、ページ構成、吹き出し配置、Vision QAまでを行う漫画制作ワークフローを提供するとREADMEは説明しています。READMEによると、コマ単位で画像プロンプトまたは台詞を編集して再生成でき、QAの修正を受けて最大3回再試行できます。これらは作者の説明であり、独立した実機検証はありません。

## 目的・背景

- 単一のアイデアから、編集可能な漫画ページを作る自律型の仮想漫画スタジオとして説明されています。READMEでは、ローカルの軽量Stable Diffusion 1.5を使い、ストーリー計画、画像生成、ページ構成、品質確認をつなぐ構成としています。

## 依存関係

- README記載の要件はPython 3.11以降、Node.js LTSとnpm、Stable Diffusion 1.5チェックポイント、OpenAI互換のチャット／ビジョンAPIエンドポイントです。NVIDIA GPUとCUDA対応PyTorchビルドを推奨し、CPUは小規模テスト向けとされています。LoRAとネガティブ埋め込みは任意です。

## 実行条件

- READMEの手順では、依存パッケージをインストールし、Stable Diffusion 1.5チェックポイントをmodels/base/に配置して、.envにAPIキー、ベースURL、チャットモデル、ビジョンモデルを設定します。その後、python api.pyでバックエンド、npm run dev -- --host 127.0.0.1でフロントエンドを起動します。Windows向け手順のcd ComicBookGeneratorは、リポジトリ名Comic_Studioと一致しません。READMEはLinux/macOSでは仮想環境をsource .venv/bin/activateで有効化し、python3を使うよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、リポジトリをcloneしてPython仮想環境を作成し、requirements.txtとfrontendのnpm依存関係をインストールします。Stable Diffusion 1.5チェックポイントをmodels/base/に置き、.env.exampleを.envにコピーしてOpenAI互換APIの設定を入力します。バックエンドとフロントエンドを別々のターミナルで起動し、Storyboard欄にアイデアを入力してStart Renderingを実行します。README内のWindows用cd ComicBookGeneratorは実際のリポジトリ名と異なるため、そのままでは進めない可能性があります。

## 変更履歴

- 2026-12-26: 初回登録
