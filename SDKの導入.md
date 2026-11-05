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

Native SDKはiOSはSwift Package Manager(SPM)またはCocoaPods、AndroidはMavenを使って導入ができます。

### iOS

導入方法はアドフリくんFlutter SDKのバージョンによって異なります。**Flutter SDK 2.2.0以上の場合はSPM**、**2.2.0未満の場合はCocoaPods**を使って導入してください。

<details open>
<summary><u><b>Flutter SDK 2.2.0以上の場合（SPM）</b></u></summary>

Flutter SDK 2.2.0以上はSwift Package Manager(SPM)に対応しており、CocoaPodsでは導入できません。<br>
アプリケーションのXcodeプロジェクト（`ios/Runner.xcodeproj`）にSPMを使ってアドフリくん iOS SDKを導入します。

```
  https://github.com/glossom-dev/Adfurikun-SPM-Core
```

SPMで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#swift-package-managerを使う場合)の内容に詳しく書いてあります。<br>
アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。**Dependency Rule** には **[Up to Next Major Version]** を選択することをおすすめします。<br>
↓アドフリくん iOS SDK 4.5.0verを導入する際は以下のようになります。
```
  https://github.com/glossom-dev/Adfurikun-SPM-Afio      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-AppLovin  : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Five      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Fyber     : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-InMobi    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Maio      : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Mintegral : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Pangle    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-UnityAds  : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-Vungle    : 4.5.0
  https://github.com/glossom-dev/Adfurikun-SPM-AdMob     : 4.5.0
```

</details>

<details>
<summary><u><b>Flutter SDK 2.2.0未満の場合（CocoaPods）</b></u></summary>

アプリケーションで管理しているPodfileを使ってアドフリくん iOS SDKを導入します。

```
  pod 'AdfurikunSDK-iOS'
```

CocoaPodsで導入する方法については[こちら](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入#CocoaPodsを使う場合)の内容に詳しく書いてあります。<br>
特定バージョンを導入するとか、アプリケーションに導入するアドネットワークのみ導入するなど開発環境に合わせて導入をしてください。<br>
↓アドフリくん iOS SDK 4.3.0verを導入する際は以下のようになります。
```
# AdMob以外の全アドネットワークを導入する例です。アドネットワークを個別に指定しない場合、デフォルトで全アドネットワークが導入されます。
  pod 'AdfurikunSDK-iOS/Afio', '4.3.0'
  pod 'AdfurikunSDK-iOS/AppLovin', '4.3.0'
  pod 'AdfurikunSDK-iOS/Five', '4.3.0'
  pod 'AdfurikunSDK-iOS/Fyber', '4.3.0'
  pod 'AdfurikunSDK-iOS/InMobi', '4.3.0'
  pod 'AdfurikunSDK-iOS/ironSource', '4.3.0'
  pod 'AdfurikunSDK-iOS/Maio', '4.3.0'
  pod 'AdfurikunSDK-iOS/Mintegral', '4.3.0'
  pod 'AdfurikunSDK-iOS/Pangle', '4.3.0'
  pod 'AdfurikunSDK-iOS/UnityAds', '4.3.0'
  pod 'AdfurikunSDK-iOS/Vungle', '4.3.0'
```

</details>

### Android

Android版の Native SDK の導入には Gradle を使用します。<br>
導入方法については、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入)のページの「1. 事前準備」〜「4. AdMob関連の設定」を参考にしてください。<br>
↓アドフリくん Android SDK 4.5.0verを導入する際は以下になります。
 ```
・android/build.gradleのallprojectsのrepositoriesに下記のコードを追加します

        google()
        mavenCentral()
        maven { url "https://imobile-maio.github.io/maven" }                                            // Maio
        maven { url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }                    // Afio
        maven { url 'https://artifact.bytedance.com/repository/pangle' }                                // Pangle
        maven { url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }   // Mintegral
        maven { url 'https://github.com/glossom-dev/AdfurikunSDK-Android/raw/master' }                  // Adfurikun    

・android/app/build.gradleのdependenciesに下記のコードを追加します

    // AndroidXライブラリ
    implementation 'androidx.annotation:annotation:1.3.0'
    implementation 'androidx.appcompat:appcompat:1.3.1'
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0'
    implementation "androidx.constraintlayout:constraintlayout:2.1.0"
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
    // GoogleServiceAds
    implementation 'com.google.android.gms:play-services-ads:25.4.0'        // AdMobを利用する場合
    // Kotlin
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.1.0'
    // Adfurikun
    implementation 'jp.adfully:adfurikunsdk:4.5.0'
    // 各アドネットワーク追記
    implementation 'com.applovin:applovin-sdk:13.6.4'                       // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.20.0'                       // UnityAds
    implementation 'com.maio:android-sdk-v2:2.0.9@aar'                      // Maio
    implementation 'com.vungle:vungle-ads:7.7.8'                            // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:3.1.1'                   // Five
    implementation 'com.amoad:amoad-sdk:5.2.32'                             // Afio
    implementation 'com.pangle.global:pag-sdk:8.2.0.4'                      // Pangle
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:17.1.81'   // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.4.7'                        // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:11.4.1'       // InMobi
 ```

#### ProGuard の設定
アプリ側で ProGuard を使用する場合、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/ProGuardの設定)のページを参考にしてください。
