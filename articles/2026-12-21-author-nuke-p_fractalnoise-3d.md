---
name: "Nuke用ノード P_FractalNoise：ポジションパスから3Dに貼り付くノイズを作る手順と機能"
genre: "article"
url: "https://vfx-desk.com/articles/nukepedia-p-fractalnoise"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138082490636177815"]
fetched_at: "2026-12-30T23:29:15.213713+00:00"
---

# Nuke用ノード P_FractalNoise：ポジションパスから3Dに貼り付くノイズを作る手順と機能

## テーマ

- Nuke用ギズモP_FractalNoiseを紹介する記事。ポジションパスを使って3Dレンダリング上の位置に沿うフラクタルノイズを作り、カメラ視点が変わっても模様が物体に付いた状態になる仕組みと、マスク用途、調整項目、導入手順を説明する。

## 著者の主張

- 記事と配布ページの説明では、srcにポジションレイヤーを含む画像を入力し、既定ではArnoldのposition_aaを読む。ワールド座標のポジションパスを使える。17種のフラクタル、複数のセルノイズ、明暗調整、Size・Center・Seed・Complexity等を扱い、Axisタブからノイズ全体を3D空間で移動・回転・拡大縮小できる。出力はrgbaまたはrgbを保ったalphaのみで、Mix調整と他レイヤーの通過にも対応すると説明されている。記事に記載された導入手順は、ZIPを展開しgizmosフォルダを自身の.nukeへコピー、初回のみinit.pyへnuke.pluginAddPath('./gizmos/dt48plus')を追加、Nuke再起動後にノードを呼び出すというもの。

## 裏取り・注意点

- Nukepediaの作者掲載ページで、Nuke 16.0以降・Windows、Nuke 16.0と17.1での作者テスト、GPU（BlinkScript）またはCPUでの処理、個人・学校・商用利用無料を確認した。作者の説明・テスト報告であり、独立した実機検証ではない。配布ページはサインインまたは登録を求める。作者独自のdt48plus Freeware Licenceは素材ファイルの再配布、販売、改変版の公開等を制限する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: dt48plus Freeware Licence（2026年表記）。個人・学校・商用の仕事で無料利用可。ツール自体の販売・貸与・同梱・有料アクセス、許可のないファイル再配布、改変したツールの公開等は禁止。（出典: https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/）
商用利用: 可。個人・学生・商用の仕事に無料で使用でき、作成した画像・映像は利用者が保持できる。ツール素材の再配布・販売は作者の書面許可なしでは不可。（出典: https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/）
クレジット表記: 対象: Nuke用P_FractalNoise gizmo。Nukepedia掲載のdt48plus Freeware Licenceでは作者名またはライセンス表記を削除することを禁止しているため、配布素材内の作者名・ライセンス表記を保持する必要がある。作品のクレジット欄への掲載義務や指定クレジット文言は明記されていない。（出典: https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/）
対応ファイル形式: 配布ZIPにはREADME.txtと.nukeフォルダが含まれると記載。個別の拡張子・形式の完全な一覧は確認できず。（出典: https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/）

## 出典

- 記事本文・公開日: https://vfx-desk.com/articles/nukepedia-p-fractalnoise
作者掲載の配布ページ・機能説明・導入方法・対応環境・ライセンス: https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/

## 変更履歴

- 2026-12-30: 初回登録
