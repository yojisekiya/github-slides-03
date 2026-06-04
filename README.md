# Issue と PR で「認識のズレ」を潰す

同僚向けに、GitHub の運用（Issue / Pull Request / 図 / Definition of Done / 用語定義）を丁寧にやると「認識のズレ」が減り、品質が上がって手戻り＝工数も削減できる、という話を整理した勉強会スライド。reveal.js 製・単一HTML・全31枚。同期処理 vs イベント駆動の対比シーケンス図は Mermaid で実描画。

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
- `?print-pdf` を付けて開く → ブラウザの印刷で PDF 化できる（Mermaid 図も全スライドで描画される）

## 構成

`index.html` 1ファイル完結（reveal.js / highlight / Mermaid は CDN 読み込み）。

## シリーズ

- [github-slides-01](../github-slides-01/) — stagingからbranch切る？ mainから切る？（branch運用）
- [github-slides-02](../github-slides-02/) — Enterprise開発: Repository分離とRelease運用
- github-slides-03 — Issue と PR で「認識のズレ」を潰す（このリポジトリ）
