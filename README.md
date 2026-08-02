# GAS Utilities

Google Apps Script（GAS）向けの共通ユーティリティと、Google スプレッドシートで使用する自動化スクリプトを管理するリポジトリです。

Author: Lecture Git

## コンポーネント

- [`utils/`](utils/README.md): 日付、ログ、グラフ、シート生成などの共通処理
- [`nisa/`](nisa/README.md): 投資信託の取引、基準価額、資産推移を記録・可視化するNISA運用状況トラッカー

導入方法、利用方法、テスト方法は各ディレクトリのREADMEを参照してください。

## GASへの配置パス

ルートの `.clasp.json` は `skipSubdirectories: false` に設定しています。`clasp push` 後のファイル名には、リポジトリルートからのディレクトリ名がそのまま連結されます。たとえば `nisa/html/NisaTransaction.html` は `nisa/html/NisaTransaction.html`、`utils/utils/ChartUtils.js` は `utils/utils/ChartUtils.js` という名前で配置されます。

`HtmlService.createHtmlOutputFromFile()` には拡張子を除いた完全な名前を渡すため、前者は `nisa/html/NisaTransaction` として参照します。
