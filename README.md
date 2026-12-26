# ミニプレイヤー（Cloudflare Pages 用・静的サイト）

YouTube の URL から複数の再生リストを作って連続再生する、小窓（別ウィンドウ）対応のミニプレイヤー。
Space 試作（minipureiyashi-zuo）で固めた仕様の、本番置き場所版。

## 構成
- `index.html` 1ファイルのみ（ビルド不要）。再生リストは端末の localStorage に保存。
- 再生は YouTube の素の埋め込み iframe ＋ postMessage 制御（IFrame API スクリプトは使わない。Space の配信制限で読み込めなかったため）。
- 「小窓」= Document Picture-in-Picture を第一に試し、ダメなら同じページのデッキだけ表示（#popout）を別ウィンドウで開く。自前ホストなら認証で弾かれない。
- 初期データ：マイリスト（中山の2曲）を seed 済み。

## デプロイ手順（Cloudflare Pages）
1. Cloudflare ダッシュボード → Workers & Pages → Create → Pages → Upload assets でプロジェクトを作成し、このフォルダの `index.html` をアップロード（または Git 連携）。
2. 発行された `https://<project>.pages.dev` を開き、再生と「小窓」が開くことを実機確認。
3. 問題なければ名前・カスタムドメインを後から決める。

## 経緯メモ
- 2026-12-26：Space 試作で再生方式（埋め込み＋制御チャンネル）は実証済み。小窓は Space の枠（PiP 不許可／別ウィンドウ unauthorized）では構造的に不可と確認し、自前ホストへ移す判断（中山）。
