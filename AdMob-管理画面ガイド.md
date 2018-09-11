## AdMob 管理画面

- [AdMob管理画面リンク](https://apps.admob.com/)

## STEP1 Appの登録

- AdMob 管理画面にログインし、 アプリ > アプリを追加 より、 利用されるアプリの登録を行ってください。

・ アプリ登録後、発行されるアプリIDを控えておいてください。（メディエーション機能実装時に、ApplicationIDとして利用します。）

## STEP2 広告ユニットの登録

- 広告ユニット > 広告ユニットを追加から、広告ユニットの追加をしてください。
- 該当する広告ユニット一覧は、下記を参考にしてください。

・ 広告ユニット対応一覧
広告ユニット作成時に、各広告に対応した広告種類を選択してください。

| 広告種類        | 選択する広告種類 |
| ------------- |:-------------:|
| インライン広告      | バナー |
| インターステイシャル広告 | インタースティシャル |
| インフィード AfiO広告 | バナー |
| インタースティシャル AfiO広告 | インタースティシャル |

・ 広告ユニット作成後、表示される広告ユニットIDを控えてください。（メディエーション実装時に、adUnitIdとして利用します。）

## Networksの登録

Networks > Custom networks > Custom networksからCustom SDK networkを選択し、AMoAdのネットワークを追加してください。<br/>
また、追加後に追加したネットワークのEnabledがONになっているか確認してください。

・ Eventとjsonデータの登録
広告種類によって、それぞれEventとjsonデータを登録してください。

| 広告種類        | Custom Event Class | Custom Event Class Data |
| ------------- |:-------------:| ------------- |
| インライン広告      | AMoAdMoPubAdapterBanner | {"sid": "sidの値を入力してください"} |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial | {"sid": "sidの値を入力してください"} |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio | {"sid": "sidの値を入力してください",　"file": "viewのファイル名を入力してください"} |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio | {"sid": "sidの値を入力してください"} |

## Segmentの設定

Segments > Global Segment一覧で、作成したad unit一覧に対し、AMoAdのネットワークのEnabledがONになっているか確認してください。