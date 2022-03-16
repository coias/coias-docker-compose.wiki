# 必要なもの
* docker (dpcker-compose): https://www.docker.com/products/docker-desktop
* vscode: https://azure.microsoft.com/ja-jp/products/visual-studio-code/
* curl, git (CLIコマンド)

(macの場合はhomebrewで入れる, brewが無い場合 
```$/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```
その後

```
$brew install curl
$brew install git
```

## アプリケーションのダウンロードとビルド

codeコマンドが走るようにシンボリックリンクを作成

```$ln -s /Applications/Visual¥ Studio\ Code.app/Contents/Resources/app/bin/code /usr/local/bin/code``` =>今後のアップデートで自動化
```$curl -sf https://raw.githubusercontent.com/aizulab/coias-docker-compose/main/code-clone | sh -s```

### VScodeの設定

Visual Studio Code内部で Remote – Containers をインストール

### Docker Desktopの設定

上のDockerマークからDashboard => 設定(上の歯車マーク) => Use Docker Compose V2にチェックマークを入れる => 右下の Apply & Restart をクリック

```$cd coias-docker-compose```  
```$./code-open``` => vscodeの画面が開く

左下の=><= マークから Reopen in Containerを選び, COIAS_program_github と coias-front-app ディレクトリを再度開く => イメージ作成 (うまくいかない場合はPCごと再起動)  
「使う」  
coias-docker-compose/code-openをターミナルで実行 => vscodeの窓が2つ開く  
左下の=><= マークから Reopen in Containerを選び, COIAS_program_github と coias-front-app ディレクトリを再度開く  
FastAPI側(COIAS_program_github)の窓の左側の矢印をクリック  
左上のCOIAS FastAPIの横の矢印をクリック => backend立ち上がり  
(ブラウザで http://localhost:8000/docs#/ でbackendの操作可能)  
coias-ftont-app側の窓の左側の矢印をクリックし、上のLaunch Chromeの横の矢印をクリック => frontendのChromeブラウザ立ち上がり  

coias-docker-compose/COIAS_program_github/SubaruHSC 以下に好きなだけfitsファイルを置く  
フロントのファイルから5個選ぶ => backend側の画面で  
INFO:     172.18.0.1:59980 - "POST /uploadfiles/ HTTP/1.1" 200 OK  
が出るまで待つ  
右上の全自動処理を押す => backend側の画面で  
INFO:     172.18.0.1:59984 - "PUT /AstsearchR?binning=4 HTTP/1.1" 200 OK  
が出るまで待つ  
上の 探索/再測定 を押す  
COIAS.pyの中身 (四角のずれあり、全領域を表示できてない) => 右側のチェックボックスに新天体を選ぶ  
探索終了を押す (番号を0番からにしてもらう)  
ReCOIAS.pyの中身のはず  
(探索終了を押すとmpc4.txtをsend_mpc.txtにrename、AstsearchR_afterReCOIASを実行してもらうようにする)  
(上のレポートを押すと、send_mpc.txtの中身を表示してもらうようにする)