## 手順

以下の手順でアップデートしてください。

### 1. ソースコードをアップデート

ターミナルで以下のコードを実行

```
cd ~/lab/happycock/
git fetch
git checkout add_sound_reactive_player
git pull origin add_sound_reactive_player
```

### 2. 以下の手順でコンパイル

ターミナルにて以下のコマンドを実行
```
open ~/lab/happycock/apps/myApps/clubProjectionMapping/clubProjectionMapping.xcodeproj
```

- 起動したXCodeの左上の停止ボタンの右にある文字がclubProjectionMapping Releaseになっていることを確認。なっていなければ、クリックしてReleaseに変更
- Command+B

### 3. 本番に反映

~/書類/mainディレクトリの元のアプリケーションを別名に変更

~/lab/happycock/apps/myApps/clubProjectionMapping/bin/clubProjectionMapping.app
を~/書類/mainに移動

subでも同様の作業を行う。

### 4. 設定ファイルを記述

#### 音反応素材に関する設定
音反応素材に関してはsetting.xmlのmovie読み出し部分を
```xml
<movie filename="sound_reaction.mov" endFrame="9000"></movie>
```
のように`endFrame`属性を定義。
`endFrame`は実際にフレーム数です。
30fps程度で動くので、`30*[秒数]`の値を入力します。

#### Weddingの映像に関する設定
Birthdayと同階層に以下のように`weddingMovies`を記述
```xml
<birthdayMovies>
  <movie filename="BD_1.mov"></movie>
</birthdayMovies>
<weddingMovies>
  <movie filename="WD_1.mov"></movie>
</weddingMovies>
```

### 4. テスト

実行し、エラーが起きないことを確認する。

### 5. もしエラーが起きたら

3での移動させたアプリケーション名をもとに戻す。

## 動かし方

WeddingはBirthdayにメッセージを送るツールの

```
send /birthday [name]
```

の部分を

```
send /wedding [name]
```

として、Birthdayと同様の操作をする。