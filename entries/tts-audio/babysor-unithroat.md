---
name: "UniThroat"
genre: "tts-audio"
url: "https://github.com/babysor/UniThroat"
repo: "babysor/UniThroat"
license: "MIT"
language: "Rust"
created: "2021-08-07"
updated: "2027-01-01"
forks: 5123
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 884190
archived: false
flags: ["unverified"]
risk_notes: "READMEは音声エンジンで「Zero neural networks」と説明する一方、録音分析と発話計画にはニューラルネットワークを使うと記載している。作者の機能説明であり、独立した性能・再現性確認は未実施。"
stars: 36850
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2138854973983322179"]
fetched_at: "2027-01-02T05:08:42.955549+00:00"
---

# UniThroat

## 出来ること

- 公式READMEによると、音声合成、3秒の音声を使う音声クローン、録音からの声の再構成、声道の動きを可視化するVoice X-Rayを提供する。ローカルTTS API、CLI、ブラウザの3D Studio、MCP Server、ComfyUI Custom Nodes等の利用経路も掲載されている。これらはREADME上の説明で、独立した動作・品質検証は行っていない。

## 目的・背景

- 作者は、音声エンジンで空気と振動をシミュレーションし波形を生成する物理声道方式を掲げている。READMEには、録音分析と発話計画にはニューラルネットワークを使うとも記載されている。

## 依存関係

- README記載のEN v1 Pure-Physical Route AではRust FDTDエンジンと`weights/`内のMIT ONNX weightsを使い、`brain`を`pip install -e brain`で導入する。ネイティブCLIの利用にはRust不要と説明されている。

## 実行条件

- README記載の事前ビルドCLIはLinux x86_64、macOS arm64/x86_64、Windows x86_64向け。ローカルTTS APIはDockerまたはリポジトリから起動でき、READMEはCPU-onlyと説明している。実際の環境での起動確認はしていない。

対応言語: READMEには英語・簡体字中国語・日本語のREADMEリンクがある。また、複数言語対応CLIと記されているが、機能別の対応言語一覧は提示された抜粋では確認できない。（出典: https://github.com/babysor/UniThroat）
日本語対応: README自体に日本語版へのリンクがあるが、音声入力・音声出力機能の日本語対応は提示されたREADME抜粋では確認できない。（出典: https://github.com/babysor/UniThroat）

## 最短手順

- READMEのEN v1手順: `git clone --depth 1 https://github.com/babysor/UniThroat.git`、`cd UniThroat`、`(cd engine && cargo test --release && cargo build --release --bin ut-clean)`、`pip install -e brain`。その後、例として`unithroat --mode tts --text "I have been waiting for you." --voice en_01 --out tts.wav`を実行する。

## 変更履歴

- 2027-01-02: 初回登録
