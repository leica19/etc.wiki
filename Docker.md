# install

### ubuntu

http://docs.docker.jp/linux/step_one.html

# push時の注意

タグでエイリアスをつけて、そのエイリアス名でpushしないとエラーになる。

きいつけなはれ。俺。

# dettach

ctrlを押した状態でP、Qを順番に押す。

# トラブルシューティング

## docker build

### error: unpacking of archive failed on file /usr/sbin/で死んだとき

https://qiita.com/kaakaa_hoe/items/602f0cef1fa50ebdcbfc

## dockerfile

### .dockerignore で不要なファイルを除外

Dockerfileをもとにbuild コマンドを実行すると

Dockerfile の存在するディレクトリ以下のファイルすべてが "build context" として 

Docker デーモンに転送されます。

### コピー用途ならば ADD ではなく COPY

### RUN で cd するのではなく WORKDIR を利用

### EXPOSE は -P のヒント

EXPOSEで提供される情報は -P でbind する際や

コンテナ同士を link するときの情報として使用されます。

EXPOSEで指定したポート番号は必ずしもホストのインタフェースに bind されないことに注意してください。

コンテナを実行する管理者の判断によっては、そもそも -P オプションが付与されなかったり 

-p (小文字) で一部のポートしか bind されない状態でコンテナが作成される可能性があります。

### Dockerfile 内で ENV を利用可能

ENV foo /bar

としておくと、コンテナ内だけでなく以降の Dockerfile 内の ENV, ADD, COPY, WORKDIR, EXPOSE, VOLUME, USER で $foo が利用できます。

WORKDIR $foo

### VOLUME で作成したボリュームは rm -v で削除可能

コンテナを削除 rm する際に -v オプションを付与するとボリュームも削除されます。

$ docker rm -v コンテナ名

# tensor

https://github.com/tensorflow/tensorflow/tree/master/tensorflow/tools/docker