# EC-CUBE Commands

EC-CUBE Commands は、EC-CUBE / Symfony の `php bin/console` コマンドを VS Code の右クリックメニューからすばやく選び、統合ターミナルへ挿入するための拡張機能です。

選択したコマンドは自動実行されません。ターミナルへ入力された内容を確認し、必要な引数を追加してから実行できます。

## バージョン

現在のバージョン: `0.0.3`

## 主な機能

- エクスプローラーまたはエディターの右クリックメニューからコマンド一覧を表示
- コマンド名、カテゴリ、説明、実行コマンドで検索
- VS Code の表示言語が日本語の場合、Quick Pick の説明を日本語で表示
- 日本語以外の表示言語では英語の説明を表示
- 選択したコマンドを統合ターミナルへ挿入
- ターミナルが開いていない場合は `EC-CUBE` ターミナルを自動作成
- EC-CUBE、プラグイン、Composer、Symfony、Doctrine、キャッシュ、デバッグ、Lint、ルーティング、メール、翻訳、Messenger、Secrets、Security などのコマンドを収録

## 使い方

1. VS Code で EC-CUBE プロジェクトを開きます。
2. エクスプローラーまたはエディター上で右クリックします。
3. `EC-CUBE: Show Command List` を選択します。
4. Quick Pick で実行したいコマンドを検索して選択します。
5. 統合ターミナルにコマンドが挿入されます。
6. 必要な引数を追記し、内容を確認してからターミナルで `Enter` を押します。

## 収録コマンド

### EC-CUBE

- `eccube:install`
- `eccube:fixtures:load`
- `eccube:generate:proxies`

### EC-CUBE Plugin

- `eccube:plugin:generate`
- `eccube:plugin:install`
- `eccube:plugin:enable`
- `eccube:plugin:disable`
- `eccube:plugin:uninstall`
- `eccube:plugin:update`

### EC-CUBE Composer

- `eccube:composer:install`
- `eccube:composer:require`
- `eccube:composer:update`
- `eccube:composer:remove`
- `eccube:composer:require-already-installed`

### Symfony Console

- `about`
- `list`
- `help`
- `completion`

### Cache / Assets

- `cache:clear`
- `cache:warmup`
- `cache:pool:clear`
- `cache:pool:delete`
- `cache:pool:list`
- `cache:pool:prune`
- `assets:install`

### Debug / Router / Lint

- `debug:autowiring`
- `debug:config`
- `debug:container`
- `debug:event-dispatcher`
- `debug:router`
- `debug:translation`
- `debug:twig`
- `debug:validator`
- `router:match`
- `lint:container`
- `lint:twig`
- `lint:xliff`
- `lint:yaml`

### Doctrine

- `doctrine:cache:clear-collection-region`
- `doctrine:cache:clear-entity-region`
- `doctrine:cache:clear-metadata`
- `doctrine:cache:clear-query`
- `doctrine:cache:clear-query-region`
- `doctrine:cache:clear-result`
- `doctrine:database:create`
- `doctrine:database:drop`
- `doctrine:database:import`
- `doctrine:fixtures:load`
- `doctrine:mapping:info`
- `doctrine:query:dql`
- `doctrine:query:sql`
- `doctrine:schema:create`
- `doctrine:schema:drop`
- `doctrine:schema:update --dump-sql`
- `doctrine:schema:update --force`
- `doctrine:schema:validate`

### Doctrine Migrations

- `doctrine:migrations:current`
- `doctrine:migrations:diff`
- `doctrine:migrations:dump-schema`
- `doctrine:migrations:execute`
- `doctrine:migrations:generate`
- `doctrine:migrations:latest`
- `doctrine:migrations:list`
- `doctrine:migrations:migrate`
- `doctrine:migrations:rollup`
- `doctrine:migrations:status`
- `doctrine:migrations:sync-metadata-storage`
- `doctrine:migrations:up-to-date`
- `doctrine:migrations:version`

### Development / Runtime

- `make:command`
- `make:controller`
- `make:entity`
- `make:form`
- `make:migration`
- `messenger:consume`
- `messenger:failed:remove`
- `messenger:failed:retry`
- `messenger:failed:show`
- `messenger:setup-transports`
- `messenger:stop-workers`
- `secrets:decrypt-to-local`
- `secrets:encrypt-from-local`
- `secrets:generate-keys`
- `secrets:list`
- `secrets:remove`
- `secrets:set`
- `security:hash-password`
- `swiftmailer:email:send`
- `mailer:test`
- `translation:extract`
- `translation:pull`
- `translation:push`

## 必要条件

- Visual Studio Code `1.90.0` 以上
- `php bin/console` を使用する EC-CUBE プロジェクト
- VS Code の統合ターミナルから PHP を実行できる環境

## 拡張機能の設定

この拡張機能は設定項目を追加しません。

## リポジトリ

- GitHub: https://github.com/TakashiHishiki/ec-cube-commands
- Publisher: `colscenery`
- License: MIT

## Release Notes

### 0.0.3

- VS Code の表示言語が日本語の場合、Quick Pick の説明を日本語で表示するようにしました。
- 日本語以外の表示言語では、これまで通り英語の説明を表示します。

### 0.0.2

- EC-CUBE、EC-CUBE Composer、Symfony、Doctrine、Cache、Debug、Lint、Router、Mail、Translation、Messenger、Secrets、Security などのコマンドを追加しました。
- Quick Pick の説明を英語のカテゴリとコマンド詳細に更新しました。
- パッケージ情報、リポジトリリンク、リリースドキュメントを更新しました。
- 既存の拡張機能アイコンを継続して使用しました。

### 0.0.1

- 初回リリース。
- 右クリックメニューから EC-CUBE の `bin/console` コマンド一覧を表示できるようにしました。
- 選択したコマンドを自動実行せず、ターミナルへ挿入するようにしました。

## License

MIT
