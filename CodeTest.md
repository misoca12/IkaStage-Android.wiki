コーディング課題提出物として以下のサンプルアプリを開発しました。

IkaStage-Android
--
ソースコードは当リポジトリで公開しています。  
https://github.com/misoca12/IkaStage-Android

概要
--
[Spla2 API](https://spla2.yuu26.com/)から取得したデータを表示するAndroidアプリです。

API
--
利用しているAPIは以下となります。
* https://spla2.yuu26.com/regular/schedule
* https://spla2.yuu26.com/gachi/schedule
* https://spla2.yuu26.com/league/schedule
* https://spla2.yuu26.com/coop/schedule

ライブラリ
--
利用しているライブラリは[README](https://github.com/misoca12/IkaStage-Android/blob/develop/README.md)に記述しています。

アーキテクチャ
--
[Android Architecture Componentsのガイドライン](https://developer.android.com/jetpack/docs/guide#the_final_architecture)で推奨されているアーキテクチャを採用しています。

#### Activity/Fragment -> ViewModel with LiveData
ViewModelのインスタンスはViewModelProvidersを利用して生成することでライフサイクルが管理されたりインスタンスが再利用されます。  
そのためViewModelではなくViewModelProviders.FactoryのインスタンスをInjectしています。  
  
MatchFragmentではViewModelProviders.ofの第一引数にActivityを渡したところ、ViewPagerで利用しているFragmentが全て同じViewModelのインスタンスを参照してしまい、全てのページが同じ内容になってしまったためFragmentを渡すようにしました。  

#### ViewModel with LiveData -> Repository
MatchViewModelではmatchをMutableLiveDataとして宣言しており、この
値が変更されるとInjectされているRepositoryからデータを取得し、Observerに通知されるようになっています。
  
リポジトリパターンを用いることでデータアクセスに関する処理をビジネスロジックから切り離すことで抽象化し、関心の分離やテスタビリティの向上を意識しています。

#### Repository -> Remote Data Source
RepositoryではAPIからデータを取得するために必要なSpla2ApiがInjectされています。
またHTTP通信に必要なOkHttp、Retrofit、MoshiもInjectされています。

#### Repository -> Local Data Source
今回は期限の都合上最低要件であるAPIからデータを取得するリモートアクセスのみ実装しています。  
ローカルデータのアクセスはRoomを用いたデータの永続化とDBからの取得を想定しています。

苦労した点
--
daggerの構築時に記述の誤りによるエラーが出ても原因がわかりづらいため一番苦労しました。  
しかし、苦労した分ボイラープレートコードの削減やテスタビリティの向上という恩恵は大きいと感じました。
DaggerFragmentやDaggerAppCompatActivityを継承して利用することで明示的にAndroidInjection.injectを呼び出す必要すらないのは便利です。

Architecture ComponentsのLiveDataとViewModelは初めて利用したのですが、Publisherからの変換をすることでRxJavaと絡めて利用できるため使いやすい印象を受けました。

参考
--
今回の課題作成にあたり、以下のリポジトリの設計を参考に開発しました。
* https://github.com/googlesamples/android-architecture-components/tree/master/GithubBrowserSample
* https://github.com/satorufujiwara/kotlin-architecture-components
