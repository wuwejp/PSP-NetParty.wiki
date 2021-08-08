# PSP NetPartyについて

![blue](https://github.com/montehunter/PSP-NetParty/raw/master/icon/blue48.png)
![green](https://github.com/montehunter/PSP-NetParty/raw/master/icon/green48.png)
![red](https://github.com/montehunter/PSP-NetParty/raw/master/icon/red48.png)

PSP NetParty (ネトパ・PNP) は、XLink KaiやMHP Tunnelのように<br/>
インターネットを経由したPSPの通信プレイを可能にするトンネリングソフトです。<br/>
部屋やチャットなどにはTCP、PSPのトンネル通信にはTCPかUDPを選択して使用します。<br/>

**<span style="color:blue">クライアント側のポート開放は基本的に必要ありません。</span>**

- このソフトウェアはフリーソフト(GPL)です。
- 開発者・テスターによる十分なテストをした上での配布となっておりますが、<br/>
  このソフトウェアを利用した事によるいかなる損害も作者は一切の責任を負いません。<br/>
  自己の責任の上で使用して下さい。
- 配布、転載などは自由に行なってかまいません。

## ダウンロード
最新リリースバージョンは **0.8** です (2011/10/6)

\[ [バージョン更新履歴](https://github.com/montehunter/PSP-NetParty/releases) \]

\[ [実装予定・要望リストのまとめ](https://github.com/montehunter/PSP-NetParty/wiki/%E8%A6%81%E6%9C%9B%E3%81%BE%E3%81%A8%E3%82%81) \]

![PSP NetParty概要図](https://github.com/montehunter/PSP-NetParty-web/raw/main/images/overview.gif)

## 動作環境・必要なもの
プレイクライアント(PlayClient)の動作には以下のものが必要です
- [Java Runtime Environment](https://www.java.com/ja/)\
  こちらで動作確認しているバージョンは1.6.0です。
- XLink Kai対応の無線LANアダプタ\
  各メーカーよりUSBのアダプタが1000~2000円ほどで販売されています。\
  アダプタ選びについては、以下のユーザーご協力による利用統計を参考にしてみてもいいかと思います。\
  http://vote1.fc2.com/result/10593727/1/

\[Windows\]
- WinPcap - http://www.winpcap.org/ \
  最新バージョンをインストールすれば大丈夫です。\
  こちらで動作確認しているバージョンは4.1.2です。

\[Mac OSX / Linux / Unix系\]
- libpcap (バージョンは0.9)
  MacやLinuxでも動作させることは可能ですが、\
  アダプタのドライバ対応状況やアプリ実行にroot権限が必要なことから、\
  Windows版に比べて難易度は高いです。

## クライアント・サーバーの使い方
\[ [クライアント(PlayClient)](https://github.com/montehunter/PSP-NetParty/wiki/%E3%83%97%E3%83%AC%E3%82%A4%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88(PlayClient)%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6) \]

\[ [各種サーバー](https://github.com/montehunter/PSP-NetParty/wiki/%E5%90%84%E7%A8%AE%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6) \]

## アプリケーションのファイル・フォルダ構成
```
 PSPNetParty
  ├ icon
  │ └ *.png
  ├ jar
  │ ├ PlayClient.jar
  │ ├ PspNetParty.jar
  │ └ *.jar
  ├ about.txt
  ├ PublicServerList
  ├ PlayClient.exe (Windowsのみ)
  ├ pnp_shindan.exe (Windowsのみ)
  ├ _pnpwlan.dll (Windowsのみ)
  └ jnetpcap.dll (Windowsの場合）