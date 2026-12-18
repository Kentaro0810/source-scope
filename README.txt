SourceScope Pro v2.0 - GitHub Pages + Cloudflare Workers

[1] GitHub Pages (画面)
GitHubでPublicリポジトリ source-scope を作成。index.htmlを一番上にアップロード。
Settings > Pages > Deploy from a branch > main / (root) > Save。
公開先は https://YOUR_USERNAME.github.io/source-scope/ のようになります。

[2] Cloudflare Workers (取得API)
Cloudflare > Workers & Pages > Create > Workerを作成。
Workerのコードをworker.jsの内容で置き換えてデプロイ。
Settings > Variables and Secretsで ALLOWED_ORIGIN を追加。
値は https://YOUR_USERNAME.github.io （末尾スラッシュなし、パスなし）。
wrangler.jsonc はGitHub連携/Wranglerデプロイ用の設定例です。YOUR_USERNAMEを変更してください。
Workerの公開URL (例 https://sourcescope-api.xxxxx.workers.dev) をコピー。

[3] 接続
GitHub Pagesの画面を開き、上部のAPI欄にWorkerの公開URLを入力し「APIを設定」。
公開サイトのURLを解析欄に入力して「解析開始」。

重要: CloudflareのWorkerのコードはGitHub Pagesにはアップロードしません。
重要: WorkerのALLOWED_ORIGINは画面のGitHub Pagesのoriginと一致させてください。
重要: CORSのアクセス元制限は認証ではありません。公開Workerは第三者に直接呼ばれる可能性があります。大量アクセス対策にはCloudflare側のレート制限や認証が別途必要です。

制限: 公開HTML/CSS/JSの取得のみ。ログインページの裏側、サーバー側ソース、実行後のDOM、画像バイナリは取得しません。最大1.5MB/ファイル。リダイレクトは停止します。IP指定やローカルホスト名は拒否します。完全なSSRF防御や本番公開向け認証を保証するものではありません。個人用の試作として利用してください。
