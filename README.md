# Mani サンプルセットアップ

このディレクトリには、`mani` を使用して複数のリポジトリを管理するための完全なサンプルが含まれています。

## ディレクトリ構成

- `mani.yaml`: プロジェクトとタスクの定義を行うメイン設定ファイル。
- `mani-user-sample.yaml`: ユーザー固有の設定例（例：`docker-compose` コマンドの上書きなど）。
- `frontend/`: NodeJS プロジェクトの例。
- `backend/`: Docker プロジェクトの例。
- `infra/`: その他インフラプロジェクトの例。

## 始め方

1.  **初期化**:
    ```bash
    mani run init --all
    ```
    全プロジェクトで `make init` を実行します。

2.  **ブランチの切り替え**:
    ```bash
    mani run checkout
    ```
    各プロジェクトで定義されたデフォルトブランチ（`main` または `master`）に切り替えます。

3.  **アプリケーションの起動**:
    ```bash
    mani run start --all
    # ノードプロジェクトのみ起動する場合
    mani run start --tags node
    ```

## 高度な使用法

### ユーザー固有の設定

コマンドを上書きする必要がある場合（例：`docker compose` の代わりに `docker-compose` を使う場合）、ユーザー設定ファイルを使用できます。

```bash
export MANI_USER_CONFIG=$PWD/mani-user-sample.yaml
mani run docker-up --tags docker
```

### カスタムタスク

`mani.yaml` には以下のようなタスクが定義されています：
- `create-branch`: プロジェクト固有のプレフィックスを付けてブランチを作成します。
- `pr`: リポジトリ固有の設定で GitHub PR 作成をシミュレーションします。
- `clean`: git ワークスペースをクリーンアップします。
