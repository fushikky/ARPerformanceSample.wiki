# ARPerformanceSampleのWiki
ARKit3 (AR Foundation) を使ってARパフォーマンスを行うためのサンプルプロジェクトです。

arfoundation-samplesを使用しています。
[GitHub - Unity-Technologies/arfoundation-samples: Example content for Unity projects based on AR Foundation](https://github.com/Unity-Technologies/arfoundation-samples)

## 実行環境
以下のソフトウェア、バージョンで動作確認ができています。
(2019/12現在)
- Mac OS (10.14.5)
- Xcode (11.3)
- Unity (2019.2.16f1)
- iOS対応端末 (A12/A12X Bionic 以上のチップを搭載した端末)
[ARKit 3 - Augmented Reality - Apple Developer](https://developer.apple.com/augmented-reality/arkit/)
  - iPhone XR
  - iPhone XS/XS Max
  - iPhone 11/11 Pro/11 Pro Max
  - iPad Air (第3世代)
  - iPad mini (第5世代)

## 動作手順
こちらのレポジトリをcloneもしくはZipでダウンロードして展開し、UnityEditorで開いてください。すでに各種設定済みなので、cloneしてビルドするだけで実機で動作するはずです。XcodeプロジェクトとしてビルドするためにiOS Build Supportが必要です。Add Modulesからインストールしましょう。
　動作させるシーンのみチェックを入れた状態でXcodeプロジェクトとしてビルドします。動作シーン(と用途)は下記の通りです。
- MotionCaptureSample (モーションキャプチャを使用して演出を追加)
- OcculusionSample (people occulusionを使用して人物抽出)

## プロジェクト内容の説明

以下のパスにarfoundation-samplesのmasterブランチの内容をそのまま入れてあります。
- Assets/Externals/arfoundation-samples-master
(ARKit3のタグやブランチがなかったので、commit hashで指定してあります。)

Unity Package Managerを使用して以下のパッケージを導入しています。
AR Foundation()
Unity Package Managerで入れるパッケージのバージョン
- AR Foundation (3.1.0)
- 

## シーンの説明
## MotionCaptureSample
モーションキャプチャーを使ってエフェクトを発生させます。
シーンPath
- Assets/Scenes/MotionCaptureSample.unity

- ControlledRobotオブジェクト(hierarchy上)
- MotionEffectSample.cs
- HumanBodyTracker.cs

## OcculusionSample
PeopleOcculusionを使って
一部こちらのサンプルのコードを参考にしています。
[ARFoundationとARKit3で光学迷彩的エフェクト - Qiita](https://qiita.com/kitasenjudesign/items/2cbe031f40877067b58d)

- Assets/Scenes/OcculusionSample.unity

- OcculusionSample.cs
- OcculusionSample.shader















