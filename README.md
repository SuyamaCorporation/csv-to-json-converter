# CSV ↔ JSON 双方向変換

## 概要
CSV と JSON を相互変換する単一 HTML ツール。区切り文字自動検出、ヘッダ有無切替、出力形式選択をサポート。全処理はブラウザ内で完結し、データはサーバに送信されません。

## 使い方
1. `index.html` をブラウザで開く
2. 上部タブで「CSV → JSON」または「JSON → CSV」を選択
3. テキスト直接入力またはファイルアップロード (最大 5MB)
4. 区切り文字・ヘッダ・出力形式を選択して「変換実行」
5. 「コピー」または「ダウンロード」で出力取得
6. 直近 5 件の入力履歴から再利用可能

## 機能
- CSV → JSON: 区切り自動検出 (カンマ/タブ/セミコロン)・ヘッダ有無切替・array-of-objects / array-of-arrays 切替
- JSON → CSV: CSV/TSV/Semicolon 出力選択・ヘッダ自動生成・複数オブジェクトのキー和集合対応
- 整形済 JSON プレビュー (インデント 2)
- ファイルアップロード (FileReader API、最大 5MB)
- localStorage に直近 5 件の入力履歴保存

## 技術
- HTML/CSS (Tailwind CDN) + Vanilla JS
- localStorage API・FileReader API・Clipboard API
- 自前 CSV パーサ (RFC4180 準拠の quote 処理)

## 制約・注記
- ローカル処理のみ・データはサーバに送信されません
- 5MB を超えるファイルは読み込めません (ブラウザ負荷防止)
- ネストされた JSON オブジェクトは平坦化せず、CSV セル内に `[object Object]` 文字列として出力されます
- 履歴は localStorage 上限 (5MB 程度) に依存
