## pub.devから導入した場合

1. 以下コマンドを実行してアドフリくんFlutterSDKを最新版にアップデートします。

      ```
      $ flutter pub upgrade adfurikun
      ```

## 手動ダウンロードして導入した場合

1. [アドフリくん管理画面](https://adfurikun.jp/adfurikun/download)からアドフリくんFlutterSDKをダウンロードして解凍します。

2. 既存のadfurikunSDK_Flutter_movierewardフォルダと入れ替えます。

3. アップデート前に導入するアドネットワークを指定していた場合は、お手数ですが再度設定し直す必要があります。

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
