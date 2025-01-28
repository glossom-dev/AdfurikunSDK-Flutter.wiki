# SDKの導入について

Flutter環境のアドフリくんSDKを導入するには、アドフリくん Native SDKと Flutter Plugin SDKの2つを導入する必要があります。<br>

Native SDKはiOSとAndroidそれぞれあり、アドフリくんが提供する全ての機能が実装されているものです。<br>
Flutter Plugin SDKはNative SDKをFlutter開発環境に合わせるもので、アドフリくんの機能をFlutterでも使えるようにしています。<br><br>

## Plugin SDKの導入方法

### pub.devから導入する方法

1. 以下コマンドを実行してアドフリくんFlutterSDKをアプリに導入します。

      ```
      $ flutter pub add adfurikunsdk
      $ flutter pub get
      ```

※ AdMobを使用する場合、iOSでは ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

key | string
:--- | :---
`GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID

</details>

2. アプリのDartコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。

      ```
      import 'package:adfurikunsdk/adfurikun.dart';
      ```

### 手動ダウンロードして導入する方法

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんFlutterSDKをダウンロードして解凍し、アプリディレクトリ内に移します。
2. アプリのpubspec.yamlを以下のように修正します。

      ```yaml
      dependencies:
        adfurikunsdk:
          path: ./adfurikunSDK_Flutter_moviereward
      ```

      ※. 「path:」には 1. でダウンロードした「adfurikunSDK_Flutter_moviereward」のパスを指定します。

3. 以下コマンドを実行してアドフリくんFlutterSDKをアプリに導入します。

      ```
      $ flutter pub get
      ```

※ AdMobを使用する場合、iOSでは ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

key | string
:--- | :---
`GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID

</details>

4. アプリのDartコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。

      ```
      import 'package:adfurikunsdk/adfurikun.dart';
      ```

## Native SDKの導入方法

Native SDKはCocoaPodsとMavenを使って導入ができます。

### iOS

アプリケーションで管理しているPodfileを使ってアドフリくん iOS SDKを導入します。

```
  pod 'AdfurikunSDK-iOS'
```

CocoaPodsで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#CocoaPodsを使う場合)の内容に詳しく書いてあります。<br>
特定バージョンを導入するとか、アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。

CocoaPodsを利用しない場合には、[手動で追加する](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#手動で追加する場合)方法もありますので確認してください。

### Android

アドフリくん Android SDKの導入はGradleを使います。

導入については[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/SDKの組み込み)の内容を参考してください。

また、アドフリくんSDKのバージョンに合わせた各アドネットワークの情報は[バージョンによる情報](https://github.com/glossom-dev/AdfurikunSDK-Android/tree/master)にもありますので、アプリケーションのGradleファイルに書いてください。
