<div>
<img width="172" height="61" src="https://www.amoad.com/images/logo.png">
</div>

# AMoAd AdMob Mediation for iOS

## 対応バージョン
iOS 8.0 以降、 Xcode 9 以降

## 対応広告一覧
| 広告種類        | 対応可否 |
| ------------- |:-------------:|
| インライン広告      | ○ |
| インターステイシャル広告 | ○ |
| ネイティブ HTML広告     | |
| インフィード広告 | |
| プリロール広告 | |
| インフィード AfiO広告 | ○ |
| インタースティシャル AfiO広告 | ○ |
| WebView広告 | |
| Playable広告 | |

## 事前準備

### STEP1: AMoAd SDKの導入

- [AMoAd SDK導入ガイド](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89) を参考に amoad-ios-sdk を導入してください。

### STEP2: Google-Mobile-Ads-SDKの導入

- [Google-Mobile-Ads-SDK チュートリアル > Get Started](https://developers.google.com/admob/ios/quick-start) を参考に Google-Mobile-Ads-SDK を導入してください。

### STEP3: AMoAdAdMobAdapterの導入

- Project Navigator を開き、amoad-ios-admob-mediation > Modules フォルダ以下のファイルをすべてドラッグ＆ドロップしてください。

### STEP4: AdMob管理画面での各種設定

- 詳しくは [AdMob管理画面ガイド]( AdMob-管理画面ガイド ) を参考にしてください。

#### その他、関連ドキュメント

- [AdMob　メディエーションに関して](https://support.google.com/admob/answer/3063564?hl=ja&ref_topic=7383089)
- [Google Mobile Ads SDK for iOS](https://developers.google.com/admob/ios/quick-start)

## 実装ガイド

- 実装については、amoad-ios-admob-mediation内の、AMoAdAdMobDemoを参考にしてください。

- Modulesの各CustomEventClassファイルは、ご要望に応じて編集可能となっております。

- AMoAd広告に対する各Propertyの割り当て、AMoAdSDK　DelegateメソッドからのGoogleMobileAdsSDKのDelegateメソッドへの通知などは、自由にカスタマイズして使用する事が可能となっております。

- 詳しくは下記のリンク先の、amoad-ios-sdk概要・実装ガイドをご参考にしてください。

- [AMoAd SDK for iOS Wiki](https://github.com/amoad/amoad-ios-sdk/wiki)

### Adapterファイル一覧

| 広告種類        | CustomEventClassファイル名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdAdMobAdapterBanner.swift |
| インターステイシャル広告 | AMoAdAdMobAdapterInterstitial.swift |
| インフィード AfiO広告 | AMoAdAdMobAdapterInfeedAfio.swift |
| インタースティシャル AfiO広告 | AMoAdAdMobAdapterInterstitialAfio.swift |

### 初期設定

- アプリIDの指定

AppDelegate > didFinishLaunchingWithOptionsにおいて、AdMob管理画面で登録したアプリIDを指定します。

```
[swift]
GADMobileAds.configure(withApplicationID: "AppID")
```

- adUnitIDの指定

adUnitIDには、AdMob管理画面で登録した広告ユニットIDを指定してください。

```
[swift]
let adUnitID = "adUnitID"
bannerView.adUnitID = adUnitID
```

- テスト時のdeviceIDの指定

テスト時の実機debugに関しては、各device毎のIDを指定する必要があります。

```
[swift]
let request = GADRequest()
request.testDevices = ["deviceID"]
```

### バナー広告に関して

#### ローテーションについて
- AMoAd 管理画面の枠の設定で、「自動更新間隔(秒)」を 0 に設定してください。（AdMob管理画面 > 広告ユニット > 詳細設定 > 自動更新で設定した値でのローテーション間隔となります。）

### インフィードAfio広告に関して

- GADBannerView、GADCustomEventBannerを利用した、バナー広告としての配信となります。
- AdMob管理画面 > 広告ユニット > 詳細設定 > 自動更新で設定した値でのローテーション間隔となります。（手動update・clearには対応しておりません。）
- ViewControllerから、作成したviewを AMoAdAdMobAdapterInfeedAfio Classに渡す仕様となっています。

```
[例 ViewController, swift]

let request = GADRequest()

// 作成したadViewをcustomEventへ渡す
let extras = GADCustomEventExtras()

// setExtrasのkeyには"adView"を指定してください
// forLabelには管理画面で作成したcustomEventのlabel名を入力してください
extras.setExtras(["adView": adView], forLabel: "customEventlabel名")
request.register(extras)

```
