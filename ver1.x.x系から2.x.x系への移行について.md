# ver1.x.x系から2.x.x系への移行について
ver1.x.x系から2.x.x系への移行に際して、一部のAPIが変更されました。<br>
以下の内容を確認し、必要に応じてコードの修正を行ってください。

## 動画リワード広告
### 変更されるAPI
`AdfurikunRewardListener`の定義が変更されました。
```dart
typedef AdfurikunRewardListener(
    AdfurikunRewardCallback? callback,
    String? appId,
    String? adNetworkKey,
    int? errorCode,
    int? errorMessage,
    List<AdNetworkError>? adNetworkErrorList,
    bool? isRewarded);
```
- 報酬付与の有無を示す`isRewarded`パラメータが追加されました。
- 詳細は[[動画リワード広告クラスの説明]]をご参照ください。
