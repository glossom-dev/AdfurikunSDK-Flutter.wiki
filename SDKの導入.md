## pub.devから導入する方法
※. [pub.dev](https://pub.dev/packages/adfurikun)から導入する方法は全てのアドネットワークが導入されます。<br>
※. 特定のアドネットワークのみ導入したい場合は、[手動ダウンロードして導入する方法](#手動ダウンロードして導入する方法)をご利用下さい。
1. 以下コマンドを実行してアドフリくんFlutterSDKをアプリに導入します。

      ```
      $ flutter pub add adfurikun
      $ flutter pub get
      ```

2. iOSの場合、AdMobを使用する為 ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

    key | string
    :--- | :---
    `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID

3. アプリのDartコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。

      ```
      import 'package:adfurikun/adfurikun.dart';
      ```

## 手動ダウンロードして導入する方法

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんFlutterSDKをダウンロードして解凍し、アプリディレクトリ内に移します。
2. アプリのpubspec.yamlを以下のように修正します。

      ```yaml
      dependencies:
        adfurikun:
          path: ./adfurikunSDK_Flutter_moviereward
      ```

      ※. 「path:」には 1. でダウンロードした「adfurikunSDK_Flutter_moviereward」のパスを指定します。

3. 以下コマンドを実行してアドフリくんFlutterSDKをアプリに導入します。

      ```
      $ flutter pub get
      ```

4. 導入するアドネットワークを指定します。OS毎に以下を行います。

    <details>
    <summary><u><b>Android</b></u></summary>

    * 「adfurikunSDK_Flutter_moviereward/android/build.gradle」ファイルを開き、導入しないアドネットワークの行を削除します。

        例： Maven形式のUnityAdsとAdColonyを削除する場合

        ```
       「adfurikunSDK_Flutter_moviereward/android/build.gradle」ファイル
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        rootProject.allprojects {
      　   repositories {
           google()
           jcenter()
              maven { url "https://jitpack.io" }
              # 削除 maven { url "https://adcolony.bintray.com/AdColony" }
              maven { url "https://sdk.tapjoy.com/"}
              ...

         dependencies {
           implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
           implementation 'jp.adfully:adfurikunsdk:3.10.4'
           # 削除 implementation 'com.adcolony:sdk:x.x.x'
           # 削除 implementation 'com.applovin:applovin-sdk:x.x.x'
           ...
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        ```

      　例： ローカル上のFile形式のFiveとPangleを削除する場合

        ```
        「adfurikunSDK_Flutter_moviereward/android/build.gradle」ファイル
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
         dependencies {
           implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
           implementation 'jp.adfully:adfurikunsdk:3.10.4'
           # 削除 implementation (name:"pangle-sdk-x.x.x.x",ext:"aar")
           # 削除 implementation (name:"FiveAd-xxxxxxxx", ext:"jar")
           ...
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        
        「adfurikunSDK_Flutter_moviereward/android/libs」フォルダ
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        ・「FiveAd-xxxxxxxx.jar」ファイルを削除
        ・「pangle-sdk-x.x.x.x.aar」ファイルを削除
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        ```

    </details>

    <details>
    <summary><u><b>iOS</b></u></summary>

    * 「adfurikunSDK_Flutter_moviereward/ios/adfurikun.podspec」ファイルを開き、導入しないアドネットワークの行を削除します。

        例： UnityAdsとAdColonyを削除する場合

        ```
        「adfurikunSDK_Flutter_moviereward/ios/adfurikun.podspecファイル」
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        s.dependency 'AdfurikunSDK-iOS/AppLovin'
        # 削除 s.dependency 'AdfurikunSDK-iOS/UnityAds'
        # 削除 s.dependency 'AdfurikunSDK-iOS/AdColony'
        s.dependency 'AdfurikunSDK-iOS/Maio'
        s.dependency 'AdfurikunSDK-iOS/Tapjoy'
        s.dependency 'AdfurikunSDK-iOS/Vungle'
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        ```

    * アプリビルド時に上記「adfurikun.podspec」ファイルに残したアドネットワークが導入されます。アプリビルド成功した後「アプリディレクトリ/ios/Podfile.lock」ファイルで導入されたアドネットワークを確認出来ます。

        ```
        「アプリディレクトリ/ios/Podfile.lockファイル」
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        - adfurikun:
          - AdfurikunSDK-iOS/AppLovin
          - AdfurikunSDK-iOS/Maio
          - AdfurikunSDK-iOS/Tapjoy
          - AdfurikunSDK-iOS/Vungle
        〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜〜
        ```
    </details>

5. iOSでAdMobを使用する場合、 ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

    key | string
    :--- | :---
    `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID

6. アプリのDartコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。

      ```
      import 'package:adfurikun/adfurikun.dart';
      ```
