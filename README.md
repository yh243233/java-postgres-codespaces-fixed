# Codespaces Java + PostgreSQL 最小構成

DockerをCodespace内部に追加インストールせず、Codespaces側のDocker Composeで
Java開発用コンテナとPostgreSQLコンテナを同時に起動します。

1. このZIPを展開し、`.devcontainer` を含む中身をGitHubリポジトリのルートへアップロード。
2. GitHubの Code → Codespaces → Create codespace on main を実行。
3. ブラウザVS Codeのターミナルで以下を実行。

```sh
java -version
javac Main.java && java Main
```

DBの確認は、CodespaceのターミナルではなくGitHubのCodespaces作成ログで
PostgreSQLのhealthcheck成功を確認するか、ターミナルから以下を実行します。
（このappコンテナにはDocker CLIを追加していません）

```sh
# JavaコンテナからDBポートへ接続できるか確認（bash TCP）
timeout 5 bash -c 'echo > /dev/tcp/db/5432' && echo 'PostgreSQL port is reachable'
```

SQLを実行して検証したい場合は、Codespacesのターミナルで
`sudo apt-get update && sudo apt-get install -y postgresql-client`
を実行してから

```sh
PGPASSWORD=demo psql -h db -U demo -d demo -c 'SELECT 1;'
```

※デモ用認証情報です。実際のアプリではSecrets等を使ってください。
※コンテナのフルリビルドやCodespace削除ではDBデータが消える可能性があります。
