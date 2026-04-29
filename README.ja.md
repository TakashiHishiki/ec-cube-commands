# EC-CUBE Commands

EC-CUBE の `bin/console` コマンドをクイックオープンからすばやく呼び出し、ターミナルに入力できる Visual Studio Code 拡張機能です。

## 機能

- エクスプローラーおよびエディタの**右クリックメニュー**から EC-CUBE コマンド一覧を開けます。
- **クイックオープン**でコマンドを絞り込み検索できます（日本語・英語の説明文に対応）。
- 選択したコマンドは**自動的にターミナルへ入力**されます。実行は `Enter` キーで行います。
- ターミナルが開いていない場合は、自動で新しいターミナルを作成します。
- すべてのコマンドは `php bin/console` 形式で入力されます。

## 使い方

1. エクスプローラーパネルまたはエディタ上で**右クリック**します。
2. コンテキストメニューから **「EC-CUBE: Show Command List」** を選択します。
3. キーワードを入力してコマンドを絞り込みます。
4. `Enter` キーで選択すると、コマンドがターミナルに入力されます。
5. 引数が必要な場合はターミナル上で追記し、`Enter` キーで実行します。

## 収録コマンド一覧

| コマンド | 説明 |
|---|---|
| `cache:clear` | キャッシュをクリアする |
| `cache:warmup` | キャッシュをウォームアップする |
| `doctrine:migrations:migrate` | マイグレーションを実行する |
| `doctrine:migrations:status` | マイグレーションの状態を表示する |
| `doctrine:migrations:diff` | エンティティの差分マイグレーションを生成する |
| `doctrine:migrations:generate` | 空のマイグレーションファイルを生成する |
| `doctrine:schema:update --force` | DBスキーマをエンティティに合わせて更新する |
| `doctrine:schema:validate` | マッピングファイルとDBスキーマを検証する |
| `doctrine:fixtures:load` | フィクスチャデータをロードする |
| `eccube:install` | EC-CUBE をインストールする |
| `eccube:plugin:install` | プラグインをインストールする |
| `eccube:plugin:uninstall` | プラグインをアンインストールする |
| `eccube:plugin:enable` | プラグインを有効にする |
| `eccube:plugin:disable` | プラグインを無効にする |
| `eccube:plugin:generate` | プラグインのひな形を生成する |
| `eccube:plugin:update` | プラグインをアップデートする |
| `debug:router` | ルーティング一覧を表示する |
| `debug:container` | DIコンテナの情報を表示する |
| `assets:install` | アセットを public ディレクトリにインストールする |
| `about` | アプリケーション情報を表示する |
| `list` | 利用可能なコマンド一覧を表示する |
| `lint:twig` | Twig テンプレートの構文チェックをする |
| `lint:yaml` | YAML ファイルの構文チェックをする |

## 動作要件

- Visual Studio Code v1.118.0 以上
- EC-CUBE 4.x を使用した PHP プロジェクト

## 拡張機能の設定

現在、設定項目はありません。

## 既知の問題

現在、既知の問題はありません。バグ報告は [GitHub Issues](https://github.com/TakashiHishiki/ec-cube-commands/issues) へお願いします。

## Marketplace

- [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=colscenery.ec-cube-commands)

## リリースノート

### 0.0.1

初回リリース。

## ライセンス

MIT
