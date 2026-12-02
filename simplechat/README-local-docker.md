# 第7回をローカルのDockerで進める

この環境はTerraform、AWS CLI、Node.jsをコンテナで実行します。リポジトリはコンテナに共有され、編集したファイルはローカルにも残ります。AWS CLIの設定とSSOのキャッシュは、リポジトリではなくDockerの名前付きボリュームに保存されます。

## 起動

リポジトリのルートで次を実行します。初回はイメージの取得とビルドに時間がかかります。

```bash
docker compose -f simplechat/compose.tools.yaml run --rm tools
```

コンテナ内で次を実行し、各バージョンを確認します。

```bash
terraform version
aws --version
node --version
```

以降はコンテナ内で `lectures/07/problem.md` のSTEP 1から進めます。`aws configure sso --use-device-code` に表示されるURLは、普段使っているローカルのブラウザで開いてください。表示されるコードを入力して認証します。

作業が終わったらコンテナ内で `exit` を実行します。再開するときは同じ `docker compose ... run` コマンドで起動します。新しいシェルでは `export AWS_PROFILE=lecture-practical-ai-engineering` を再実行し、SSOの期限が切れていれば教材に従ってログインし直します。

ファイルはローカルと共有しているため、編集やGitへのコミット・pushは普段のローカル環境から行えます。コンテナにはローカルのGit認証設定を共有していません。

AWS CLIの設定とSSOキャッシュはDockerボリュームに保存されるため、コンテナを終了しても残ります。ボリュームには認証情報が含まれるので共有しないでください。これを消してもAWSのリソースは削除されません。課題後の片付けは教材の手順で行います。

この構成は、リポジトリの所有者のUID/GIDが1000のローカル環境を前提にしています。
