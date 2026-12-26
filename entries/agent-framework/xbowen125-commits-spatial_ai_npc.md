---
name: "Spatial_AI_NPC"
genre: "agent-framework"
url: "https://github.com/xbowen125-commits/Spatial_AI_NPC"
repo: "xbowen125-commits/Spatial_AI_NPC"
license: "MIT"
stars: 86
language: "Python"
created: "2026-10-02"
updated: "2026-10-12"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 137
archived: false
flags: ["unverified"]
risk_notes: "READMEは現行版をv1.6と記載し、実機検証済みと説明しているが、この候補精査では独立した動作確認をしていない。VRMアバター、Mixamo FBX、UniVRMバイナリ、モデル重みはリポジトリに含まれない。READMEに記載のない項目は確認できていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132739941574554082"]
fetched_at: "2026-12-26T10:32:41.766718+00:00"
---

# Spatial_AI_NPC

## 出来ること

- READMEによると、OpenCVとMediaPipeを使ったカメラ・人体姿勢・顔・頭部方向・粗い視線の感知、プレイヤー位置や距離・挙手・注意・視線接触・directed speechの状態化、PythonからUnityへのUDP送信、VRM Humanoidのアイドル動作とHead/Eye LookAtを備える。会話側にはローカルSTT/TTS、OpenAI互換Agent、ルールFallback、関係メモリ、会話コンテキスト、感情状態、行動候補の採点・条件判定・Cooldown、Autonomous Controllerが記載されている。READMEはカメラ映像と音声を保存しない設計と説明している。

## 目的・背景

- Unityおよび将来のVR/XR向けに、視覚・音声の知覚状態からNPCの内部状態、行動選択、Unity上のアバター表現へつなぐ多モーダルNPCプロトタイプ。READMEは現在の段階をv1.6 Autonomous Social NPC Prototypeとし、NVIDIA LocateAnything、NVIDIA Eagle、relational world modelingは将来の研究参考で、現行版には統合していないと明記している。

## 依存関係

- README記載: Python側はOpenCV、MediaPipe、NumPy、音声機能ではsounddevice、faster-whisper、pyttsx3を使用。Unityは6000.3.25f1または互換版、VRM 1.0連携はUniVRM v0.131.2で検証したとの記載がある。VRMアバター、Mixamo FBX、UniVRMバイナリパッケージ、モデル重みはリポジトリに含まれない。

## 実行条件

- README記載の環境はWindows 10/11、Python 3.11、カメラ。音声機能にはマイクとシステムスピーカーが必要。Unity 6000.3.25f1または互換版を使用し、VRM 1.0の場合はUniVRM v0.131.2で検証したとされる。任意でOllamaまたは他のOpenAI互換Chat Completionsサービスを利用できる。

対応言語: READMEはローカルSTTのfaster-whisper多言語baseモデルについて中国語、英語、一般的な中国語・英語混在を記載。ルール応答は中国語または英語を選択する。これらの記載は、全機能で同じ言語対応を保証するものではない。（出典: https://github.com/xbowen125-commits/Spatial_AI_NPC）
日本語対応: READMEのSTT対応言語として日本語は明記されていないため、対応可否はREADMEから確認できない。ルール応答の記載は中国語と英語。（出典: https://github.com/xbowen125-commits/Spatial_AI_NPC）

## 最短手順

- READMEの手順: `conda create -n vision_ai python=3.11`、`conda activate vision_ai`、リポジトリに移動して`python -m pip install -r requirements.txt`を実行する。視覚だけを試す場合はOpenCV、MediaPipe、NumPyを先に導入できる。STTモデルは初回利用時に個別ダウンロードまたはローカルキャッシュから読み込む。READMEには、カメラからPythonのSpatial Perceptionを経由してUDP :5052でUnityへ送り、VRM Airi AvatarにBreathing IdleとHead/Eye LookAtを行わせる構成も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
