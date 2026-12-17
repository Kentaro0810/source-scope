SourceScope v1.0 - GitHub Pages edition

公開手順 (iPad):
1. GitHubで新しいPublicリポジトリを作成します (例: source-scope)。
2. Add file > Upload files で index.html をリポジトリの一番上にアップロードします。
3. Commit changes を押します。
4. Settings > Pages > Build and deployment > Deploy from a branch を選びます。
5. Branchを main / (root) にしてSaveします。
6. 公開URL (https://ユーザー名.github.io/source-scope/) を開きます。

機能: URLからのHTML取得 (CORS許可サイトのみ)、HTML内のCSS/JS抽出、外部CSS/JS一覧と個別取得、リンク/画像URL抽出、検索、コピー、個別保存、手動貼り付け。

制限: GitHub Pagesは静的ホスティングです。CORS非許可サイトのHTMLは取得できません。サーバー側ソースや非公開情報は閲覧できません。外部ファイルもCORS制限を受けます。ZIP一括保存、シンタックスハイライト、動的レンダリング解析はこの初期版には含みません。
