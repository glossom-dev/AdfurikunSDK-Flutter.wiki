アプリ側ProGuardを使う場合のみ設定必要です。<br>
・以下内容をアプリのproguard-rules.proにもコピーします。
```
下記のファイルの中：
sample/example/android/app/proguard-rules.pro

"動画リワード ProGuard設定"から
ファイルの最後まで

内容をアプリのproguard-rules.proにコピー
```

・android/app/build.gradleから下記のようにProguardを活性化します。

```
buildTypes {
   release {
      minifyEnabled true
      proguardFiles getDefaultProguardFile("proguard-android.txt"), "proguard-rules.pro"
   }
}
```
