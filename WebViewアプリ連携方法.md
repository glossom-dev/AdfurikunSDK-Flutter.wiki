# WebViewアプリにおけるアドフリくん広告SDK連携マニュアル

このマニュアルでは、WebViewアプリでアドフリくんの動画リワード広告を表示させる連携方法を説明します。

# アドフリくんFlutter SDKの導入

[SDKの導入](https://github.com/glossom-dev/AdfurikunSDK-Flutter/wiki/SDKの導入)ページを参考にアドフリくんFlutter SDKを導入します。

# Web→Flutter連携方法

Web側からFlutter側の機能（アドフリくんSDKの関数呼び出しなど）を連携するには、JavaScript Channelを使用します。

## Web側の実装

Web側では、`webkit.messageHandlers`を使用してFlutter側にメッセージを送信します。

```html
    <script>
        function OnLoadClick() {
            // Flutter側にloadHandlerメッセージを送信
            webkit.messageHandlers.loadHandler.postMessage("");
        }
        function OnPlayClick() {
            // Flutter側にplayHandlerメッセージを送信
            webkit.messageHandlers.playHandler.postMessage("");
        }
    </script>
```

上記サンプルでは、`OnLoadClick()`関数で`loadHandler`チャネルに、`OnPlayClick()`関数で`playHandler`チャネルにメッセージを送信しています。

## Flutter側の実装

Flutter側では、`WebViewController`の`addJavaScriptChannel`関数を使用して、Web側からのメッセージを受信します。

```dart
  late final WebViewController _controller;
  late final AdfurikunReward _reward;

  @override
  void initState() {
    super.initState();

    _reward = AdfurikunReward('アドフリくん広告枠ID');
    _reward.listener = notifyCallback;

    _controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      // Web側からloadHandlerメッセージを受信
      ..addJavaScriptChannel(
        'loadHandler',
        onMessageReceived: (JavaScriptMessage message) {
          _reward.load();
        },
      )
      // Web側からplayHandlerメッセージを受信
      ..addJavaScriptChannel(
        'playHandler',
        onMessageReceived: (JavaScriptMessage message) {
          _reward.play();
        },
      )
      ..loadRequest(Uri.parse('Web側のURL'));
  }
```

このコードでは、`loadHandler`と`playHandler`という2つのJavaScript Channelを設定し、それぞれでアドフリくんの動画リワード広告の読み込み、再生を行なっています。アドフリくんの動画リワード広告実装の詳細は[動画リワード広告実装方法](https://github.com/glossom-dev/AdfurikunSDK-Flutter/wiki/動画リワード広告実装方法)を参考にして下さい。

# Flutter→Web連携方法

Flutter側からWeb側にメッセージを送信する（アドフリくんSDKからのコールバック通知など）には、`WebViewController`の`runJavaScript`関数を使用します。

## Flutter側の実装

下記サンプルコードの`notifyCallback`関数で、アドフリくんSDKからのコールバックイベントに応じてWebページのタイトルを変更しています。

```dart
  void notifyCallback(AdfurikunRewardCallback? callback, String? appId, String? adNetworkKey, int? errorCode, List<AdNetworkError>? adNetworkErrorList, bool? isRewarded) {
    if (AdfurikunRewardCallback.onPrepareSuccess == callback) {
　　　 // Web側のsetTitle関数に引数'広告取得成功'を送信
      _controller.runJavaScript("setTitle('広告取得成功');");
    } else if (AdfurikunRewardCallback.onPrepareFailure == callback) {
　　　 // Web側のsetTitle関数に引数'広告取得失敗'を送信
      _controller.runJavaScript("setTitle('広告取得失敗');");
    }
    // ... その他のコールバック処理
  }
```

## Web側の実装

Web側では、JavaScript関数を定義してFlutter側からのメッセージを受け取ります。

```html
    <script>
        // 連携テスト用にh1タグのテキストコンテンツを更新
        function setTitle(val) {
            var h1 = document.getElementById("title");
            h1.textContent = val;
        }
        // ... その他の関数
    </script>
```

この`setTitle`関数は、Flutter側から渡された値でh1タグのテキストコンテンツを更新します。

# 全体のサンプルコード

上記で説明したWeb側とFlutter側の実装を組み合わせたものが、以下の全体サンプルコードになります。

## Web側の実装

```html
<!DOCTYPE html>
<html lang="ja">
    <script>
        function setTitle(val) {
            var h1 = document.getElementById("title");
            h1.textContent = val;
        }
        function OnLoadClick() {
            webkit.messageHandlers.loadHandler.postMessage("");
        }
        function OnPlayClick() {
            webkit.messageHandlers.playHandler.postMessage("");
        }
    </script>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width">
        <link rel="stylesheet" type="text/css" href="css/style.css">
    </head>
    <body>
        <h1 id="title">タイトル</h1>
        <script type="text/javascript" src="javascript/js.js"></script>
        <input type="button" value="動画ロード" onclick="OnLoadClick();"/><br />
        <input type="button" value="動画再生" onclick="OnPlayClick();"/><br />
    </body>
</html>
```

## Flutter側の実装

```dart
import 'package:adfurikunsdk/ad_network_error.dart';
import 'package:adfurikunsdk/constants.dart';
import 'package:adfurikunsdk/reward.dart';
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

class RewardPage extends StatefulWidget {
  RewardPage({Key? key}) : super(key: key);
  @override
  RewardPageState createState() => RewardPageState();
}

class RewardPageState extends State<RewardPage> {
  late final WebViewController _controller;
  late final AdfurikunReward _reward;

  @override
  void initState() {
    super.initState();

    _reward = AdfurikunReward("アドフリくんの広告枠ID");
    _reward.listener = notifyCallback;

    _controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..addJavaScriptChannel(
        'loadHandler',
        onMessageReceived: (JavaScriptMessage message) {
          _reward.load();
        },
      )
      ..addJavaScriptChannel(
        'playHandler',
        onMessageReceived: (JavaScriptMessage message) {
          _reward.play();
        },
      )
      ..loadRequest(Uri.parse('Web側のURL'));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('WebView連携サンプル')),
      body: WebViewWidget(controller: _controller),
    );
  }

  void notifyCallback(AdfurikunRewardCallback? callback, String? appId, String? adNetworkKey, int? errorCode, List<AdNetworkError>? adNetworkErrorList, bool? isRewarded) {
    if (AdfurikunRewardCallback.onPrepareSuccess == callback) {
      _controller.runJavaScript("setTitle('広告取得成功');");
    } else if (AdfurikunRewardCallback.onPrepareFailure == callback) {
      _controller.runJavaScript("setTitle('広告取得失敗');");
    } else if (AdfurikunRewardCallback.onStartPlaying == callback) {
      _controller.runJavaScript("setTitle('広告再生開始');");
    } else if (AdfurikunRewardCallback.onFinishedPlaying == callback) {
      _controller.runJavaScript("setTitle('広告再生終了');");
    } else if (AdfurikunRewardCallback.onFailedPlaying == callback) {
      _controller.runJavaScript("setTitle('広告再生失敗');");
    } else if (AdfurikunRewardCallback.onAdClose == callback) {
      if (isRewarded == true) {
        _controller.runJavaScript("setTitle('広告を閉じた(報酬付与対象)');");
      } else {
        _controller.runJavaScript("setTitle('広告を閉じた(報酬付与対象外)');");
      }
    }
  }

  @override
  void dispose() {
    _reward.destroy();
    _reward.listener = null;
    super.dispose();
  }
}
```
