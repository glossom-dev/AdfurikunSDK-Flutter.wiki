## GDPR関連設定方法

アプリを EU 圏内のユーザー向けに提供する場合、個人情報の利用に関してユーザーから適切な同意を得る必要があります。<br>
アドフリくん SDK では、提供されている API を通じて、ユーザーの同意状況を GDPR に対応したアドネットワークへ通知することが可能です。

 ### APIの呼び出し

`AdfurikunSdk`クラスの以下のメソッドを使用して、ユーザーの同意有無を設定できます。<br>
アプリのユーザーが EU 圏外の場合、設定する必要はありません。<br>
EU 圏内のユーザーに対してのみ、同意状況に応じてこの API を呼び出してください。

```dart
static void setUserConsent(bool hasUserConsent)
```

 `hasUserConsent` | ユーザが個人情報使用について同意しているか
 :--- | :---
 `true` | EU 圏内のユーザが個人情報使用について同意している
 `false` | EU圏内のユーザが個人情報使用について同意してない

 ### GDPR対応するアドネットワーク

|アドネットワーク|
| :-: |
|AdMob| 
|AppLovin|
|Fyber|
|InMobi|
|IronSource|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|

## COPPA関連設定方法

アプリをリリースするにあたり、COPPA への対応が必要な場合は、以下の API を使用して設定を行ってください。<br>
なお、COPPA への対応が不要な場合は、本 API を呼び出さないでください。

### APIの呼び出し

`AdfurikunSdk`クラスの以下のメソッドを使用して、ーザーが 13 歳未満であるかどうかを設定できます。

```dart
static void setChildDirected(bool isChildDirected)
```

`isChildDirected` | ユーザが13歳未満かを設定
:--- | :---
`true` | COPPA に準拠し、個人情報を使用せずに広告を配信する
`false` | COPPA の対象外として、個人情報を利用した広告配信が可能になる

### COPPA対応するアドネットワーク

|アドネットワーク| 補足
|:---|:---
|AdMob|
|AppLovin|※`true`の場合は機能が無効化され、一切配信のない状態になります。
|Fyber|
|InMobi|
|IronSource|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|

## Google Families Policy関連設定方法（Androidのみ）

アプリをリリースする際に Google Families Policy への対応が求められる場合、以下の API を使用して設定を行ってください。<br>
なお、Google Families Policy への対応が不要な場合は、この API を呼び出さないでください。

### APIの呼び出し

`AdfurikunSdk`クラスの以下のメソッドを使用して、アプリが13歳未満の子供を主な対象としているかどうかを設定できます。

```dart
static void setGoogleFamiliesPolicy(bool isGoogleFamiliesPolicy)
```

`isGoogleFamiliesPolicy ` | アプリが 13 歳未満の子供向けであるかの設定
:--- | :---
`true` | Google Families Policy に準拠し、個人情報を使用せずに広告を配信する<br>（13 歳未満の子供向け、または子供を含むすべてのユーザー向けアプリ）
`false` | Google Families Policy の対象外として、個人情報を利用した広告配信が可能になる

### Google Families Policy対応するアドネットワーク

アドネットワーク| 補足
:--- | :---
AdMob|
AppLovin|※`true`の場合は機能が無効化され、一切配信のない状態になります。
Fyber|
InMobi|
IronSource|
UnityAds|
Vungle|

## 子供向けアプリケーションに対する、特定アドネットワークの無効化について

アプリが主に13歳未満の子供向けに設計されている場合、以下の API を使用して設定を行ってください。<br>
アドフリくん SDK では、提供されている API を通じて、子供向けアプリでは利用できないアドネットワークの動作を封鎖することができます。

### API の使用方法

`AdfurikunSdk`クラスの以下のメソッドを使用して、子供向けアプリでの特定アドネットワークの動作を無効化します。

```cpp
static void applicationIsForChild()
```

### 対応するアドネットワーク

アドネットワーク| 補足
:--- | :---
AppLovin|[AppLovinの利用規約](https://www.applovin.com/terms/) に従い、子供向けアプリでは無効化