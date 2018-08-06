## 1. ライブラリ

[NativeBase](https://nativebase.io/)を利用

本家のGetStartedに「Setup with CRNA」の項目があるので、基本はそちらに従って設定  
https://docs.nativebase.io/docs/GetStarted.html

ただし、Robotoフォント読み込み完了前にNativeBaseを使用した  
コンポネントのレンダリングが走ってしまうとエラーが発生するため、  
以下の記事を参考に記載のある方法で回避する必要があった。  

https://qiita.com/yusuke1111/items/c9d11a2a6cc1cefae728

カスタマイズは以下の「Setup to theme NativeBase apps」を参考に設定  
（特に今は活用していないですが）

https://docs.nativebase.io/Customize.html#theaming-nb-headref

## 2. スタイルの指定