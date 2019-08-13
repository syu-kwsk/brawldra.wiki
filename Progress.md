7/22 pythonの機械学習を用いたsomethingをつくろうって話した   
7/23 Rのinstall packageのinstall
```R
sudo vim /etc/apt/sources.list
deb http://cran.ism.ac.jp/bin/linux/ubuntu bionic/  を最下行に書き込む
gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9
gpg -a --export E084DAB9 | sudo apt-key add -
sudo apt-get update
sudo apt-get install r-base
sudo apt-get install r-base-dev
#R install

sudo apt-get install libcurl4-openssl-dev libxml2-dev
sudo apt-get install libpoppler-glib-dev
sudo apt-get install libpoppler-cpp-dev
# package install

chooseCRANmirror() //tokyoを選択
source("package_installer.R")
#R
```
  参考
  + [R install](https://www.trifields.jp/install-r-in-ubuntu-1000)
  + [R install(2)](http://memopad.bitter.jp/blog/2018/07/08/ubuntu-18-04-%E3%81%B8%E3%81%AE-r-3-5-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB/)
  + [package_installer.R](https://github.com/johnmyleswhite/ML_for_Hackers/blob/master/package_installer.R)
  + [packageのinstall](http://unageanu.hatenablog.com/entry/2016/01/09/175805)
  + [packageのinstall(2)](https://translate.google.com/translate?hl=ja&sl=en&u=https://stackoverflow.com/questions/47347272/error-installing-package-pdftools-in-r-server&prev=search)　　　　

7/29　１章「Rを利用する」終了　　
+ Rでのデータの読み込み
+ 不要なデータのクリーニング
+ 月ごとにデータを分割
+ ヒストグラムや折れ線グラフで可視化

8/3 寄り道をテーマにスマホアプリケーションを開発することに変更   
[よりみっちの構想](https://github.com/syu-kwsk/brawldra/issues/2#issue-476442121)

8/6 Android Studio install
###18.04LTS
```shell
sudo apt install openjdk-11-jdk   
sudo apt-get install lib32z1 lib32ncurses5 libbz2-1.0:i386 lib32stdc++6
```
参考   
[https://github.com/syu-kwsk/brawldra/wiki/Study](https://github.com/syu-kwsk/brawldra/wiki/Study)
     
8/10 flutter install
+ android-studio, flutter のPATHを通した
+ [https://flutter.dev/docs/get-started/install/linux](https://flutter.dev/docs/get-started/install/linux)の「Set up your Android device」まで

8/12
+ androidstudio 実機でデモを動かす
+ androidstudio エミュレータでデモを動かす
+ androidstudio 日本語化
+ androidstudio flutter,dartのPlugin install
+ androidstudio desktopアプリ化
+ [https://flutter.dev/docs/get-started/codelab](https://flutter.dev/docs/get-started/codelab)の「What you’ll build in part 1」まで        

8/13
+ androidstudio 環境設定
+ androidstudio シンタクスハイライト
+ [https://flutter.dev/docs/get-started/codelab](https://flutter.dev/docs/get-started/codelab)の「Step 4: Create an infinite scrolling ListView」まで