<!-- DockerHubLink -->
[jupyter/datascience-notebook]:https://hub.docker.com/r/jupyter/datascience-notebook/

## jupyter/datascience-notebookを雑に和訳する
- [DockerHubへのリンク][jupyter/datascience-notebook]
### 概要(What It Gives You)
- Jupyter Notebook 5.2.x
- Python言語系
  - CondaのPython 3.x環境
  - 導入済みパッケージ
    - pandas, matplotlib, scipy, seaborn, scikit-image, sympy, cython, patsy, statsmodel, cloudpickle, dill, numba, bokeh
- R言語系？
  - Conda R v3.3.xとチャンネル
  - 導入済みパッケージ
    - plyr, devtools, shiny, rmarkdown, forecast, rsqlite, reshape2, nycflights13, caret, rcurl, and randomforest, 
    - tidyverse R packages( ggplot2, dplyr, tidyr, readr, purrr, tibble, stringr, lubridate, broom )
- Julia言語系
  - Julia v0.5.x
  - 導入済みパッケージ
    - RDatasets, HDF5
- JupyterNotebookサーバーの環境
  - 非特権(root?)ユーザjovyan ( UID = 1000 ）はuserグループ( /home/jovyanと/opt/condaに管理者権限を持つ ) に属する
  - tini : コンテナのエントリポイント, 
  - start-notebook.sh : デフォルトコマンド
  - start-singleuser.sh : JupyterHubで必要なjupyter notebook サーバーのシングルユーザーインスタンスを実行するのに有用なスクリプト
  - start.sh : コンテナ内で代替のコマンドを実行する場合に便利なスクリプト（例えばipython、jupyter kernelgateway、jupyter lab）
  - 自己署名HTTPS証明とパスワードなし sudo
## 基本的な使用方法
- 以下のコマンドで、jupyter notebookサーバーが構成される。
  ```
  docker run -it --rm -p 8888:8888 jupyter/datascience-notebook 
  ```
  - ランダムに生成された認証トークンを使用することでアクセス可能な、ポート8888上のHTTP接続を待機するコンテナを開始する。
    - ノートPCの起動ログメッセージに含まれる認証トークンをメモする必要がある。

## オプション
Dockerコンテナはstart-notebook.shスクリプトをデフォルトで実行する。
start-notebook.shスクリプトが次に記された機能であるNB_UID, NB_GID, GRANT_SUDOを処理した後、jupyter notebookを実行する。

jupyterコマンドラインオプションはコンテナ起動時にstart-notebook.shを通して渡すことができる。
- jupyter notebookサーバーをデフォルトトークンではなく、IPython.lib.passwd()を用いてハッシュ化されたカスタムパスワードで安全性を保つためには以下のように起動する。
  ```
  docker run -d -p 8888:8888 jupyter/datascience-notebook start-notebook.sh --
  ```
- jupyter notebookサーバーのbase urlを設定する場合
  ```
  docker run -d -p 8888:8888 jupyter/data
  ```
- 認証を用いない場合（推奨されない)
  ```
  docker run -d -p 8888:8888 jupyter/datascience-notebook start-notebook.sh --NotebookApp.token=''
  ```
start-notebook.shを置き換えることでコンテナで独自のコマンドを実行できる。代替コマンドの詳細は、次章を参照。

## ドッカーオプション
以下を引数としてDockerコンテナの起動をカスタマイズする。
- `-e GEN_CERT=yes`

自己署名SSL証明書を生成し、暗号化されたHTTPS接続を受け入れるためにSSL認証を使用するJupyterノートブックを設定します。

- `-e NB_UID=1000`

jovyanユーザーのuidを指定します。特定のファイル所有権を持つホストボリュームをマウントする場合に便利です。このオプションを有効にするには、--user rootを指定してコンテナを実行する必要があります。 （start-notebook.shスクリプトは、ユーザーIDを調整した後にjovyanを実行します）。

- `-e NB_GID=100`

jovyanユーザーのgidを指定します。特定のファイル所有権を持つホストボリュームをマウントする場合に便利です。このオプションを有効にするには、--user rootを指定してコンテナを実行する必要があります。 （start-notebook.shスクリプトは、グループIDを調整した後にjovyanを実行します）。

- `-e GRANT_SUDO=yes`
jovyanユーザーにパスワードレスsudo機能を提供します。 OSパッケージをインストールするのに便利です。このオプションを有効にするには、--user rootを指定してコンテナを実行する必要があります。 （start-notebook.shスクリプトはsudoersにjovyanを追加した後にjovyanになります）。ユーザーを信頼している場合、またはコンテナが隔離されたホスト上で実行されている場合にのみ、sudoを有効にする必要があります。

- `-v /some/host/folder/for/work:/home/jovyan/work`
ホストマシンのディレクトリをコンテナ内のフォルダとしてマウントします。コンテナが破棄された後でもノートブックやその他の作業を保存したい場合に便利です。コンテナ内のノートブックユーザまたはグループ（NB_UIDまたはNB_GID）にホストディレクトリ（sudo chown 1000 / some / host / folder / for / workなど）への書き込みアクセスを許可する必要があります。

### SSL証明書
SSLキーと証明書ファイルをコンテナにマウントし、JupiterノートブックでHTTPS接続を受け入れるように設定することができます。たとえば、notebook.keyとnotebook.crtを含むホストフォルダをマウントするには、次のようにします。
```
docker run -d -p 8888:8888 \
    -v /some/host/folder:/etc/ssl/notebook \
    jupyter/datascience-notebook start-notebook.sh \
    --NotebookApp.keyfile=/etc/ssl/notebook/notebook.key
    --NotebookApp.certfile=/etc/ssl/notebook/notebook.crt
```
また、あなたは鍵と証明書の両方を含む単一のPEMファイルをマウントすることがあります。
例えば、
```
docker run -d -p 8888:8888 \
    -v /some/host/folder/notebook.pem:/etc/ssl/notebook.pem \
    jupyter/datascience-notebook start-notebook.sh \
    --NotebookApp.certfile=/etc/ssl/notebook.pem
```
いずれの場合も、Jupyterノートブックは、鍵と証明書がBase64でエンコードされたテキストファイルであることを期待しています。証明書ファイルまたはPEMは、1つ以上の証明書（例えば、サーバ、中間、およびルート）を含有してもよいです。

SSLを使用しての詳細については、以下を参照してください。

ドッキングウィンドウ・スタック/例の使用方法については、レッツ・暗号化しますが、一般に公開ドメインにこれらのスタックを実行すると、証明書を。
jupyter_notebook_config.pyこのドッカーイメージが自己署名証明書を生成する方法のためのファイル。
Jupyterノートブックドキュメント、一般的に、公共のノートブック・サーバの実行に関するベストプラクティスについては、そのほとんどが、このイメージでエンコードされています。
Conda環境
デフォルトのPython 3.xのConda環境に存在します/opt/conda。

コマンドjupyter、ipython、python、pip、及びconda（とりわけ）は、両方の環境で利用可能です。便宜上、あなたは関係なく、どのような環境のいずれかの環境にパッケージをインストールすることができ、次のようなコマンドを使用して、現在アクティブになっています。

# install a package into the default (python 3.x) environment
pip install some-package
conda install some-package
代替コマンド
start.sh
start.shスクリプトはデフォルトと同じ機能をサポートstart-notebook.shするスクリプトを（例えば、GRANT_SUDO）、しかし、あなたは、任意のコマンドを実行するために指定することができます。例えば、テキストベースの実行にipythonコンテナにコンソールを、次の手順を実行します。
```
docker run -it --rm jupyter/datascience-notebook start.sh ipython
```
または、代わりに古典的なノートブックのJupyterLabを実行するために、次のコマンドを実行します。
```
docker run -it --rm -p 8888:8888 jupyter/datascience-notebook start.sh jupyter lab
```
あなたがこのイメージから新しいDockerfileを引き出すなどのサブコマンドで追加Jupyterアプリケーションをインストールすると、このスクリプトは、特に有効であるjupyter console、jupyter kernelgatewayなど、

他人
あなたは提供されているスクリプトをバイパスして、任意の起動コマンドを指定することができます。その場合は、上記の文書の特定の機能は、（例えば、機能しないことに注意してくださいGRANT_SUDO）。