# SDKの導入について

Flutter 開発環境にアドフリくんSDKを導入するには、「Native SDK」と「Flutter SDK」の2つを導入する必要があります。<br>

Native SDK は iOS と Android それぞれに存在し、アドフリくんが提供する全ての機能が実装されています。<br>
Flutter SDK は Native SDK を Flutter 開発環境に適合させます。これにより、アドフリくんの機能を Flutter でも使用可能になります。

## Flutter SDKの導入方法

### pub.devから導入する方法

1. 以下コマンドを実行して Flutter SDK をアプリに導入します。

      ```
      $ flutter pub add adfurikunsdk
      $ flutter pub get
      ```

※ AdMobを使用する場合、iOSでは ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

key | string
:--- | :---
`GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID

2. アプリのDartコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。

      ```
      import 'package:adfurikunsdk/adfurikun.dart';
      ```

### 手動ダウンロードして導入する方法

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)から Flutter SDK (`adfurikunSDK_Flutter_moviereward_{バージョン番号}.zip`) をダウンロードして解凍し、アプリディレクトリ内に移します。
2. アプリのpubspec.yamlを以下のように修正します。

      ```yaml
      dependencies:
        adfurikunsdk:
          path: ./adfurikunSDK_Flutter_moviereward
      ```

      ※. 「path:」には 1. でダウンロードした「adfurikunSDK_Flutter_moviereward」のパスを指定します。

3. 以下コマンドを実行して Flutter SDK をアプリに導入します。

      ```
      $ flutter pub get
      ```

> [!NOTE]
> AdMobを使用する場合、iOSでは ios/Runner/Info.plistに以下の値を設定する必要があります。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)
> key | string
> :--- | :---
> `GADApplicationIdentifier ` | AdMobの管理画面で作成したアプリID

4. アプリのDartコードに以下インポート文を追加し、ビルドします。成功するとSDKが正常に導入されています。

      ```
      import 'package:adfurikunsdk/adfurikun.dart';
      ```

## Native SDKの導入方法

Native SDKはCocoaPodsとMavenを使って導入ができます。

### iOS

アプリケーションで管理しているPodfileを使ってアドフリくん iOS SDKを導入します。<br>
※ 現時点では、アドフリくん Flutter 1.11.0以下とアドフリくん iOS 4.0.0以上の組み合わせにおいてビルドエラーが発生する為、以下のようにバージョン3.24.1を指定してください。

```
  pod 'AdfurikunSDK-iOS', '3.24.1'
```

CocoaPodsで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#CocoaPodsを使う場合)の内容に詳しく書いてあります。<br>
特定バージョンを導入する場合など、アプリケーションに導入するアドネットワークのみ導入する等、開発環境に合わせて導入をしてください。

CocoaPodsを利用しない場合には、[手動で追加する](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#手動で追加する場合)方法もありますので確認してください。

### Android

Android版の Native SDK の導入には Gradle を使用します。<br>
導入方法については、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入)のページの「1. 事前準備」〜「4. AdMob関連の設定」を参考にしてください。<br>
※ 現時点では、アドフリくん Flutter 1.11.0以下とアドフリくん Android 4.0.0以上の組み合わせにおいてビルドエラーが発生する為、以下のようにバージョン3.24.1を指定するようにお願い致します。<br>

```
・android/build.gradleのallprojectsのrepositoriesに下記のコードを追加します
        google()
        mavenCentral()
        maven { url "https://jitpack.io" }                                                              // Vungle
        maven { url "https://imobile-maio.github.io/maven" }                                            // Maio
        maven { url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }                    // Afio
        maven { url 'https://artifact.bytedance.com/repository/pangle' }                                // Pangle
        maven { url 'https://android-sdk.is.com/' }                                                     // IronSource  
        maven { url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }   // Mintegral
        maven { url 'https://github.com/glossom-dev/AdfurikunSDK-Android/raw/master' }                  // Adfurikun    

・android/app/build.gradleのdependenciesに下記のコードを追加します
    // AndroidXライブラリ
    implementation 'androidx.annotation:annotation:1.3.0'
    implementation 'androidx.appcompat:appcompat:1.3.1'
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0'
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"
    // GoogleServiceAds
    implementation 'com.google.android.gms:play-services-ads:23.2.0'
    // Kotlin
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.8.0'
    // Adfurikun
    implementation 'jp.adfully:adfurikunsdk:3.24.1'
    // 各アドネットワーク追記
    implementation 'com.applovin:applovin-sdk:12.6.0'                       // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.12.4'                       // UnityAds
    implementation 'com.maio:android-sdk-v2:2.0.2@aar'                      // Maio
    implementation 'com.vungle:vungle-ads:7.4.2'                            // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.6.20230607'            // Five
    implementation 'com.amoad:amoad-sdk:5.2.28'                             // Afio
    implementation 'com.pangle.global:ads-sdk:6.1.0.9'                      // Pangle
    implementation 'com.ironsource.sdk:mediationsdk:8.4.0'                  // IronSource
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:16.8.81'   // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.3.5'                        // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:10.7.8'       // InMobi
```

#### ProGuard の設定
アプリ側で ProGuard を使用する場合、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入)のページの「5. ProGuardの設定」を参考にしてください。
