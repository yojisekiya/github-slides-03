# communicationの質が上がると品質が上がり、工数も削減できるというお話

同僚向けに、GitHub の運用（Issue / Pull Request / RCA / Definition of Done / 用語定義）を丁寧にやると「認識のズレ」が減り、品質が上がって手戻り＝工数が削減できる、という話を整理した勉強会スライド。reveal.js 製・単一HTML・全31枚。Issue / PR のサンプルは実物大で掲載。

## スライドを見る

- 公開版（アニメーション付き）: https://yojisekiya.github.io/github-slides-03/
  - 特定スライドへのリンクは末尾に `#/12` のように付ける
- ローカルで見る:
  ```bash
  python3 -m http.server 8000
  # → http://localhost:8000
  ```
  ※ `file://` 直開きだと CDN 読み込みで詰まることがあるので、ローカルサーバ経由推奨。

## 操作

- 矢印キー: 移動 / `F`: フルスクリーン / `S`: スピーカービュー / `Esc`: 一覧
- `?print-pdf` を付けて開く → ブラウザの印刷で PDF 化できる

## 構成

`index.html` 1ファイル完結（reveal.js / highlight プラグインは CDN 読み込み）。

## シリーズ

- [github-slides-01](../github-slides-01/) — stagingからbranch切る？ mainから切る？（branch運用）
- [github-slides-02](../github-slides-02/) — Enterprise開発: Repository分離とRelease運用
- github-slides-03 — communicationの質が上がると品質が上がり、工数も削減できるというお話（このリポジトリ）
