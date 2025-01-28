## Plugin SDKの更新

## 1.9.0以前のバージョンから更新する場合

### pub.devから導入した場合

1. 以下コマンドを実行して旧アドフリくんを削除します

      ```
      $ flutter pub remove adfurikun
      ```
      
2. 以下コマンドを実行して新アドフリくんを導入します

      ```
      $ flutter pub add adfurikunsdk
      $ flutter pub get
      ```
      
3. [Native SDKの更新](#Native-SDKの更新)を行います
      
4. [アドフリくんのimport部分の修正](#アドフリくんのimport部分の修正)を行います

### 手動ダウンロードして導入した場合

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんFlutterSDKをダウンロードして解凍します

2. 既存のadfurikunSDK_Flutter_movierewardフォルダと入れ替えます

3. アプリのpubspec.yamlファイル内の「adfurikun」部分を「adfurikunsdk」に修正します<br>

    修正前

      ```yaml
      dependencies:
        adfurikun:
          path: ./adfurikunSDK_Flutter_moviereward
      ```

    修正後

      ```yaml
      dependencies:
        adfurikunsdk:
          path: ./adfurikunSDK_Flutter_moviereward
      ```

4. [Native SDKの更新](#Native-SDKの更新)を行います

5. [アドフリくんのimport部分の修正](#アドフリくんのimport部分の修正)を行います

### アドフリくんのimport部分の修正
1. アドフリくんを利用しているアプリ実装ファイル内のimport部分を「import 'package:adfurikunsdk/〜」のようにpackage名を修正します

    修正前

      ```dart
      import 'package:adfurikun/reward.dart';
      ```

    修正後

      ```dart
      import 'package:adfurikunsdk/reward.dart';
      ```

## 1.10.0以降のバージョンから更新する場合

### pub.devから導入した場合

1. 以下コマンドを実行してアドフリくんFlutterSDKを最新版にアップデートします。

      ```
      $ flutter pub upgrade adfurikunsdk
      ```

### 手動ダウンロードして導入した場合

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんFlutterSDKをダウンロードして解凍します。

2. 既存のadfurikunSDK_Flutter_movierewardフォルダと入れ替えます。


## Native SDKの更新

Plugin SDKだけではアドフリくんは正常に動作しません。Plugin SDKを新たに導入した時、更新した時、Native SDKで更新があった時にはNative SDKの更新が必要です。

更新については[SDKの導入](SDKの導入)の方に詳細内容がありますので参考してください。
