# Basketball Scorebook — 公開準備プレビュー

このセットは、新しい独立型バスケットボールスコアブックのスタッツ表示を確認するためのプレビュー版です。

## プレビュー内容
- 自チーム・相手チームの選手別スタッツ
- PTS / 3P / 2P / FT / OR / DR / REB / AST / STL / BLK / TO / PF
- 前半（1Q・2Q）・後半（3Q・4Q）のシュートチャート
- 緑丸＋背番号＝シュート成功、赤丸＋背番号＝シュート失敗
- PNG画像保存、印刷 / PDF
- スマートフォン幅に合わせた縮小表示

## 注意
表示データはサンプルです。試合中の入力、自動集計、選手登録・交代、実際のシュート位置の記録、U12/一般・高校の競技規則切り替えは未実装です。完成版の試合記録アプリとして公開するものではありません。

## GitHub Pages 公開手順
1. GitHubで新しいリポジトリ（例：`basketball-scorebook`）を作成。
2. ZIPを解凍し、`index.html`、`README.md`、`.github`フォルダをリポジトリ直下にアップロード。
3. GitHubの Settings → Pages → Build and deployment → Source を `GitHub Actions` に設定。
4. `main` ブランチに push。Actions の実行が成功したら Pages のURLを確認。

## ファイル
- `index.html` : スタッツ画像プレビュー
- `.github/workflows/pages.yml` : GitHub Pages自動公開設定


## 検索エンジンへの登録を避ける設定
`index.html` に `noindex` を設定し、`robots.txt` で検索エンジンの巡回を拒否しています。
これは検索結果に表示されにくくする設定であり、URLを知る人以外のアクセスを遮断する認証機能ではありません。
GitHub Pagesの通常公開では、ページURLを知っている人はアクセスできます。また、公開リポジトリの場合はソースコードも閲覧できます。
