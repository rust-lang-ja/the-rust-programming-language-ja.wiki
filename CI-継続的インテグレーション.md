## CIの用途

本リポジトリでは、CI（継続的なインテグレーション）を、以下の用途に使用している。

- PR（プルリクエスト）でCIを実行し、レビュー用のHTMLを自動生成
  * PRがオープンされた時と、その後、PR元のブランチに追加コミットがあった時に、都度、実行される
- （**現時点で未実装**）masterにマージされた際にCIを実行し、CIが通ったらHTMLをgh-pagesブランチへ自動push

なお、マークアップなどに問題があっても、（2016年6月現在では）rustbookは警告やエラーを出してくれないので、品質の確認には使えない。

## CircleCIを利用

CircleCIの無料プランを利用している。

**2016年6月時点の無料プランの内容**

- 上限：ビルド時間の上限は1,500分/月
  * 本リポジトリでは１回の実行は３から５分程度なので、月間300回くらいはビルド可能と思われる
  * 上限に達した場合でも、gh-pagesへpushするHTMLの生成などをローカルのMac/PCで行えばよいので、それほど不便ではない
- １コンテナ
- 多重実行は最大４ジョブまで可能
  * 現在の設定値はデフォルトの１ジョブのまま（特に変える必要もないため）

## プロジェクトページ

[![CircleCI](https://circleci.com/gh/rust-lang-ja/the-rust-programming-language-ja.svg?style=svg)](https://circleci.com/gh/rust-lang-ja/the-rust-programming-language-ja)　https://circleci.com/gh/rust-lang-ja/the-rust-programming-language-ja

## 生成されたHTMLの閲覧や、ダウンロードの方法

1. ウェブブラウザーでPRを開く
2. 下の方にCIの結果が表示されているので「Show all checks」をクリックする
3. 「ci/circleci」の右側にある「Details」のリンクをクリックするとレポートページが開く。しかし、このプロジェクトの編集権限がない人には Artifacts（成果物）のタブが表示されない
4. そこで慌てず、URLの後ろに `#artifacts` を追加して、https://circleci.com/gh/rust-lang-ja/the-rust-programming-language-ja/03#artifacts のように開き直すと、成果物のリストが表示される
5. このリストで、例えば、1.9/book/getting-started.html を クリックすると、生成された HTML を見ることができる。

なお、標準ライブラリのドキュメントなどは、非圧縮だとサイズが大きいため、圧縮ファイル（例：public-1.9.txz）だけに含めるようにしている。

## 設定ファイルなど

### circle.yml と tools/circleci/setup-rust.sh

CIの設定は、[circle.yml](https://github.com/rust-lang-ja/the-rust-programming-language-ja/blob/master/circle.yml) に書かれている。また、[tools/circleci/setup-rust.sh](https://github.com/rust-lang-ja/the-rust-programming-language-ja/blob/master/tools/circleci/setup-rust.sh) も使用している。

**全体の流れ**

- 環境変数を設定する。その中には以下のようなものがある。
  * `RUST_NIGHTLY_RELEASE_DATE` - rustbookがnightly版を使用するので、そのビルド日付（例：`"2016-06-01"`）
  * `RUSTBOOK_GIT_URL` - rustbookソースコードのダウンロード元のgitリポジトリ（例：`https://github.com/tatsuya6502/rustbook.git`）
  * `RUSTBOOK_GIT_BRANCH` - 同リポジトリのブランチ（例：`rust-1.11.0-nightly`）
- 依存ツールやライブラリをセットアップする
  * curl, gcc, git, make といったツール類。毎回、インストール
  * Rust nightly版、cargo、rustbook。これらはみな、CircleCIにキャッシュされるので、同じバージョンを使い続ける間は、インストール時間を節約できる
- HTMLの生成
- 成果物（HTML）の保存

gh-pagesへの自動push機能は、後日、追加する予定。


### GitHubへの自動push

PRのマージなどで、masterを含むgitブランチにcommitが追加されると、CIが起動される。masterブランチのCIに限り、生成したHTMLを、masterブランチとgh-pagesブランチに対して自動的にcommitし、pushする。

**重要：自動commit時のCIのスキップ**

CIからgit commit + pushする際、そのcommitによって次のCIが起動しないよう、スキップさせることができる。本リポジトリの場合、masterブランチのCIでは、master自身とgh-pagesへpushするが、その際、両方のブランチでCIが起動しないようにする必要がある。そうしないと、masterではCIが無限ループしてしまい、gh-pagesでは、CIが不要なのに実行されて、CIの利用時間を無駄に消費してしまう。

CIのスキップは、コミットメッセージに `[ci skip]` などと書くことで実現できる。（[詳細](https://circleci.com/docs/skip-a-build/)）

### GitHub User Key

GitHubのリポジトリにpushするためには、user keyの登録が必要。User KeyはGitHubアカウントに紐付けられ、writeアクセスを持つ。現在は、[@tatsuya6502](https://github.com/tatsuya6502)に紐付けたキーを使用している。

**設定方法**

1. CircleCIのプロジェクトページ https://circleci.com/gh/rust-lang-ja/the-rust-programming-language-ja を開く
2. Project Settingsリンクをクリックする
3. メニューから、Permissions → Checkout SSH Keysを選択する
4. （初回のみ）Add user keyのところにあるAuthorize w/GitHubボタンを押す。すると、GitHubのページに遷移し、自分のGitHubアカウントのPublic SSH KeysへのAdminアクセスを追加することについて、承認を求められる。Authorize applicationボタンを押して承認する。成功すると、CircleCIのページに戻る
5. Add user keyのところにあるCreate and add <ユーザー名> user keyボタンを押す。すると、ページ一番上のキーの一覧に、<ユーザー名> user keyが追加され、選択された状態になる。これで設定OK

## 他のCIサービスなど

### wercker

2016年6月時点で [wercker](https://wercker.com) も試用したが、不便な点があり、採用を見送った（[詳細](https://github.com/rust-lang-ja/the-rust-programming-language-ja/issues/7#issuecomment-223641691)）

**良い点**：

- 指定したDockerイメージ上でCIを実行できるので、環境の制御がしやすい
- 無料プランで、事実上、無制限に使える、など

**悪い点**：

- 成果物（生成されたHTML）の閲覧が不便。オンラインでの閲覧ができず、tarballをローカルにダウンロードする必要がある

### Travis CI

[Travis CI](https://travis-ci.org)

- gh-pagesへの自動pushに使うGitHubトークンといった、センシティブな情報の管理が不便