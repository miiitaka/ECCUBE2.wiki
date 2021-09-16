## WSL2インストール

【公式】 https://docs.microsoft.com/ja-jp/windows/wsl/install-win10

## Docker のインストール

### ダウンロード

https://www.docker.com/products/docker-desktop

## EC-CUBEのインストール

### Github からクローン（Ubuntu内で）

```
git clone https://github.com/EC-CUBE/ec-cube2.git
```

※Git管理する場合はZipファイルをダウンロードしてGit管理ファイル（.git）を削除して自リポジトリにコピーする

### ディレクトリ移動
```
cd ec-cube2
```

### インストーラーのパーミッション確認
インストール用のShellファイルの権限を確認して実行権限がなければ権限を付与する

```
chmod 777 eccube_install.sh
```

### doker-compose でインストール（MySQL版）
```
docker-compose -f docker-compose.yml -f docker-compose.mysql.yml up
```
※インストール中、eccube_install.sh で Permission denied で止まってしまったら強制終了して、dockerのVolumes/Images/Containersをremoveして再度実行する。（removeしないとうまくいかないです）

## EC-CUBEへのアクセス
- フロント画面 - https://localhost:4430/
- 管理画面 - https://localhost:4430/admin/
- 管理画面のID: admin
- 管理画面のPW: password

## windowsからWSLファイルシステムへのアクセス
エクスプローラを開き、パスに\\\wsl$を入力すると、WSLのディストリビューション毎のファイルシステムにアクセスできます。

## dockerコンテナの切り替え
```
docker exec -it コンテナ名 bash
```