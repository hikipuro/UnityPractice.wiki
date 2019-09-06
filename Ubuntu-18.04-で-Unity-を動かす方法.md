## Unity Hub をインストールする

Unity Hub は複数バージョンの Unity を管理するためのソフトです。
バージョン 2017 を動作確認用に入れておいて、 2018 を主に使うというようなケースで使います。
Unity Hub をインストールしておくと、 Unity Hub の GUI からインストールしたい Unity のバージョンを選択して、簡単にインストールできるようになります。

- [Unityのダウンロードページ](https://unity3d.com/jp/get-unity/download) を開く
- 「Unity Hub の詳細はこちら」 のリンクを開く
- Unity のフォーラム (掲示板) が開くので、その中から 「Unity Hub v2.0.0 Release」のような項目を探して開く
- 最初の投稿に「Hub 2.0.0 for Linux」のように Linux 向けのインストーラのリンクが張られているので、これをダウンロードする
  - *.AppImage という形式のファイルが貼られています。これは、Linux のディストリビューションごとの差異を気にせずにインストールできるようにする、最近流行っているインストーラの形式のようです。Debian の deb パッケージのようなものです。
- ダウンロードした .AppImage ファイルに実行可能属性を追加して実行する
  - ファイルマネージャから対象ファイルのプロパティを開いて実行可能のチェックボックスを有効にするか、 chmod コマンドで実行可能属性を追加します。
- 問題なくインストールできれば Unity Hub が起動できるようになる

## Unity Hub から Unity をインストールする

- Unity Hub を起動する
  - Ubuntu の起動中アプリ一覧が表示されているバーの端の「アプリケーションを表示する」ボタンを押して、「すべて」を選ぶと Unity Hub のアイコンがあります。
- Unity のユーザ登録をする (登録済みの場合はそれを使う)
- 登録されたユーザ情報を Unity Hub に入力する
- ライセンスの管理画面が出たら、必要に応じてライセンスを選ぶ
  - 個人で使う場合は、新規で Unity Personal のライセンスを追加する (無料)
- Unity Hub の左上の 「←」ボタンを押して、最初の画面に戻る
- メニューから「インストール」を選択し、 Unity をインストールする
  - Android ビルドサポート等の追加モジュールは必要なければ今はインストールしないでも大丈夫です。 Unity Hub で後からモジュールを追加できます。
- しばらく待つとインストール完了

## Unity を起動する

- Unity Hub を開く
- メニューから「プロジェクト」を選択
- 「新規作成」ボタンを押す
- プロジェクト名等を入力して「作成」ボタンを押す
- Unity が起動する

ここで、「Failed to initialize unity graphics」と表示されて Unity が起動できない場合は、[このページ](https://forum.unity.com/threads/unity-on-linux-release-notes-and-known-issues.350256/) を開いて、必要なパッケージがインストールされているか確認してください。
「Dependencies and Recommended Packages」のところに、起動に必要なパッケージの一覧が書かれています。
簡単に確認とインストールができるように、コピペで使えるコマンド一覧を書いておきます。ターミナルに張り付けると実行できます。
一気に全部コピペすると問題が起こった時に対処できなくなりそうなので、２～３行ずつ張り付けてみて、様子を見ながらコピペしてみてください。

```bash
sudo apt install gconf-service
sudo apt install lib32gcc1
sudo apt install lib32stdc++6
sudo apt install libasound2
sudo apt install libc6
sudo apt install libc6-i386
sudo apt install libcairo2
sudo apt install libcap2
sudo apt install libcups2
sudo apt install libdbus-1-3
sudo apt install libexpat1
sudo apt install libfontconfig1
sudo apt install libfreetype6
sudo apt install libgcc1
sudo apt install libgconf-2-4
sudo apt install libgdk-pixbuf2.0-0
sudo apt install libgl1-mesa-glx
sudo apt install libgl1
sudo apt install libglib2.0-0
sudo apt install libglu1-mesa
sudo apt install libglu1
sudo apt install libgtk2.0-0
sudo apt install libnspr4
sudo apt install libnss3
sudo apt install libpango1.0-0
sudo apt install libstdc++6
sudo apt install libx11-6
sudo apt install libxcomposite1
sudo apt install libxcursor1
sudo apt install libxdamage1
sudo apt install libxext6
sudo apt install libxfixes3
sudo apt install libxi6
sudo apt install libxrandr2
sudo apt install libxrender1
sudo apt install libxtst6
sudo apt install zlib1g
sudo apt install debconf
sudo apt install npm
```
## トラブルシューティング

上のコマンドを実行しても動かない場合は、そもそも 3D (OpenGL) がうまく動いていない可能性もあるので、 glxgears を起動してみて、ギアが回っているウインドウが表示されるかチェックしてみてください。 glxgears は次のコマンドで実行できます。

```bash
sudo apt install mesa-utils
glxgears
```

## VirtualBox 上の Ubuntu で Unity が起動できない場合

次の仮想マシンの設定を確認してみてください。
設定項目がグレーアウトされて変更できない場合は、仮想マシンの電源をオフにしてから設定画面を再度開いてください。

- VirtualBox の設定画面を開く
- 「ディスプレイ」タブを開く
- 「ビデオメモリー」を 128 MB にする
- 「グラフィックスコントローラ」を VBoxSVGA にする
  - VMSVGA ではうまく動きませんでした (VirtualBox 6.0.12)。
- 「3Dアクセラレーションを有効化」のチェックを有効にする

上記の設定後、仮想マシンを起動して、

- VirtualBox のメニューから 「デバイス」 → 「Guest Additions CD イメージの挿入」
- 自動起動での実行確認画面が出たら、パスワードを入力する
- 「Press Return to close this window」が表示されるまで待つ
- 仮想マシンを再起動

この設定で Unity が起動できるようになると思います。
Guest Additions のインストールでエラーが出る場合は、次のコマンドを入力した後で再度実行してみてください。

```bash
sudo apt install build-essential
```
