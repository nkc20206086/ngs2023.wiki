XYZの軸のUIを左上に出すヤツ

* [UIの位置を調節したい](https://github.com/nkc20206086/ngs2023/wiki/_new#ui%E3%81%AE%E4%BD%8D%E7%BD%AE%E3%82%92%E8%AA%BF%E7%AF%80%E3%81%97%E3%81%9F%E3%81%84)

* [UIの大きさを調節したい](https://github.com/nkc20206086/ngs2023/wiki/_new#ui%E3%81%AE%E5%A4%A7%E3%81%8D%E3%81%95%E3%82%92%E8%AA%BF%E7%AF%80%E3%81%97%E3%81%9F%E3%81%84)

* [スクリプト説明](https://github.com/nkc20206086/ngs2023/wiki/_new#%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E8%AA%AC%E6%98%8E)


## UIの位置を調節したい
Camera > MainCamera > AxisCamera > Axis <br>
のGameObjectのPositionを調節する

## UIの大きさを調節したい
Camera > MainCamera > AxisCamera > Axis <br>
のGameObjectのScaleを調節する

## スクリプト説明
|メソッド|動作|
|---|---|
|ShowAxisUI|軸を表示するUIを表示する|
|HideAxisUI|軸を表示するUIを非表示にする|

## 使い方
`IAxisCameraSettable`を`Inject`する
`AxisCamera`を`using`する

