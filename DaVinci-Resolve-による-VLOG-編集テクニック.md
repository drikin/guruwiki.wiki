![eGPU](https://mstdn.guru/system/media_attachments/files/000/669/275/original/dc56fc0265130b6a.png)

## 目次

### はじめに（ファーストステップ）

* [はじめに](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB)
* [プロジェクトの初期設定](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)
* [素材の取り込み](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%B4%A0%E6%9D%90%E3%81%AE%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF)
* [VLOG編集基礎講座](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#vlog%E7%B7%A8%E9%9B%86%E5%9F%BA%E7%A4%8E%E8%AC%9B%E5%BA%A7)
* [キーボードショートカット](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88)

### 素材管理

* [編集素材の最適化](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%B7%A8%E9%9B%86%E7%B4%A0%E6%9D%90%E3%81%AE%E6%9C%80%E9%81%A9%E5%8C%96)
* [素材を管理するクリップカラー](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%B4%A0%E6%9D%90%E3%82%92%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8B%E3%82%AF%E3%83%AA%E3%83%83%E3%83%97%E3%82%AB%E3%83%A9%E3%83%BC)
* [別録り音声との自動同期](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E5%88%A5%E9%8C%B2%E3%82%8A%E9%9F%B3%E5%A3%B0%E3%81%A8%E3%81%AE%E8%87%AA%E5%8B%95%E5%90%8C%E6%9C%9F)
* [モノラルで収録した音声をステレオに分ける（トラックごと）](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E3%83%A2%E3%83%8E%E3%83%A9%E3%83%AB%E3%81%A6%E3%82%99%E5%8F%8E%E9%8C%B2%E3%81%97%E3%81%9F%E9%9F%B3%E5%A3%B0%E3%82%92%E3%82%B9%E3%83%86%E3%83%AC%E3%82%AA%E3%81%AB%E5%88%86%E3%81%91%E3%82%8B%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF%E3%81%94%E3%81%A8)

### 編集加工

* [AIカラグレ（自動カラーコレクション）](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#ai%E3%82%AB%E3%83%A9%E3%82%B0%E3%83%AC%E8%87%AA%E5%8B%95%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%B3%E3%83%AC%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3)
* [映像の手ブレ補正（クリップごと）](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E6%98%A0%E5%83%8F%E3%81%AE%E6%89%8B%E3%83%96%E3%83%AC%E8%A3%9C%E6%AD%A3%E3%82%AF%E3%83%AA%E3%83%83%E3%83%97%E3%81%94%E3%81%A8)
* [簡易ぼかし](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%B0%A1%E6%98%93%E3%81%BC%E3%81%8B%E3%81%97)
* [映像ノイズリダクション関連（有償機能）](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E6%98%A0%E5%83%8F%E3%83%8E%E3%82%A4%E3%82%BA%E3%83%AA%E3%83%80%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E9%96%A2%E9%80%A3%E6%9C%89%E5%84%9F%E6%A9%9F%E8%83%BD)
* [VLOG 向け音声補正](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#vlog-%E5%90%91%E3%81%91%E9%9F%B3%E5%A3%B0%E8%A3%9C%E6%AD%A3)
* [音声を整えて聴きやすくする](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E9%9F%B3%E5%A3%B0%E3%82%92%E6%95%B4%E3%81%88%E3%81%A6%E8%81%B4%E3%81%8D%E3%82%84%E3%81%99%E3%81%8F%E3%81%99%E3%82%8B)

### 出力（デリバー）

* [最終成果物を書き出す（4Kも可能）](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E6%9C%80%E7%B5%82%E6%88%90%E6%9E%9C%E7%89%A9%E3%82%92%E6%9B%B8%E3%81%8D%E5%87%BA%E3%81%994k%E3%82%82%E5%8F%AF%E8%83%BD)
* [4K出力の品質を保つ注意点](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#4k%E5%87%BA%E5%8A%9B%E3%81%AE%E5%93%81%E8%B3%AA%E3%82%92%E4%BF%9D%E3%81%A4%E6%B3%A8%E6%84%8F%E7%82%B9)
* [高音質 VLOG 必見のデリバー出力設定](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E9%AB%98%E9%9F%B3%E8%B3%AA-vlog-%E5%BF%85%E8%A6%8B%E3%81%AE%E3%83%87%E3%83%AA%E3%83%90%E3%83%BC%E5%87%BA%E5%8A%9B%E8%A8%AD%E5%AE%9A)
* [サムネイル用の画像切りだし](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E3%82%B5%E3%83%A0%E3%83%8D%E3%82%A4%E3%83%AB%E7%94%A8%E3%81%AE%E7%94%BB%E5%83%8F%E5%88%87%E3%82%8A%E3%81%A0%E3%81%97)

### プロジェクト管理

* [Daily VLOG プロジェクト管理の一例](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#daily-vlog-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E7%AE%A1%E7%90%86%E3%81%AE%E4%B8%80%E4%BE%8B)

### 追加情報

* [DaVinci Resolve Studio](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#davinci-resolve-studio)
* [有用な日本語資料](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E6%9C%89%E7%94%A8%E3%81%AA%E6%97%A5%E6%9C%AC%E8%AA%9E%E8%B3%87%E6%96%99)
* [ソフトウェアアップデート](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)
* [Waves プラグインの使用方法](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#waves-%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)
* [完全なアンインストール for macOS](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E5%AE%8C%E5%85%A8%E3%81%AA%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-for-macos)

***

# はじめに

DaVinci Resolve（ダヴィンチリゾルブ）は **無料** の編集アプリケーションです。

簡易的なビデオ編集ソフトの機能性に満足できなくなったら、こちらのソフトウェアをお試しください。Final Cut Pro X や Premiere CC に負けず劣らずの高機能な編集アプリケーションです。macOS/Windows/Linux に対応しています。

**（無料）** 今すぐダウンロード：[DaVinci Resolve | Blackmagic Design](https://www.blackmagicdesign.com/jp/products/davinciresolve/)

このページでは、そんな高機能な編集アプリケーションを試しに使い始めちゃって、どうしたらいいか右往左往している人に少しでも参考になれば嬉しいです。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# プロジェクトの初期設定

適切なプロジェクトの設定は編集環境のパフォーマンスの向上、最終成果物の品質向上に影響します。設定項目はファイルメニューの「プロジェクト設定...」または、UIの一番右下にある歯車アイコンから呼び出すことが出来ます。編集する前にぜひ設定項目を確認しましょう。

ファイル > プロジェクト設定...
* マスター設定 > タイムラインフォーマット > <br>　タイムライン解像度：**1920 x 1080 HD**<br>　タイムラインフレームレート：**29.97** フレーム/秒（素材を取り込むと固定される）<br>　再生フレームレート：29.97 フレーム/秒（下記、ビデオフォーマットに依存）
* マスター設定 > ビデオモニタリング > <br>　ビデオフォーマット：**HD 1080p 29.97**

タイムラインフレームレートと再生フレームレートは同じ値にすることで一番パフォーマンスが良くなります。29.97 で編集するつもりなら収録の時点で 29.97 で素材を撮影し、60p で編集するつもりなら 59.94 で素材を撮影してください。（フレームレートが混在しても編集は可能です）

プロジェクトを新たに作った直後、初めて素材を読み込むとタイムラインフレームレートと素材のフレームレートが一致しない時に下記のダイアログが出てくることがあります。

![フレームレート](https://mstdn.guru/system/media_attachments/files/000/244/653/original/0d0d27ea01812c96.png)

通常は、「変更しません」を選ぶことをお勧めします。

「変更」をクリックするとタイムラインフレームレートの値が変わってしまいます。編集パフォーマンスをよくするためにはタイムラインフレームレートに合わせてビデオフォーマットも変える必要があります。素材のフレームレートが最終成果物と異なる場合（素材は 59.94p だけど 29.97p で編集したい時など）は「変更しません」を選びます。通常は、変更しないことをお勧めします。

プロジェクトの設定は最終成果物に合わせて設定します。<br>4K60p の場合は下記が一般的です。
* タイムライン解像度：**3840 x 2160 Ultra HD**
* ビデオフォーマット：**UHD 2160p 59.94**

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 素材の取り込み

DaVinci Resolve では撮影した映像素材をリンク（常に参照）して編集を行います。したがって基本的には取り込んだ後にファイル名を変更したり、保存しているフォルダを変えることは推奨されません。あらかじめ自分のルールを決めて素材を管理するようにしてください。

例えば、プロジェクト名と同じフォルダを作成しておき、その中に編集で使用するであろう素材をすべて一括で保存しておくといいかもしれません。

### 素材を取り込むには

1. メディアワークスペースに切り替える
2. 左上の「メディアストレージ」を表示する（デフォルトで表示されています）
3. ボリュームツリーから素材を保存しているフォルダを開く
4. 表示された素材を、下にあるメディアプールにドラッグ<br>![メディアプールへ](https://mstdn.guru/system/media_attachments/files/000/637/962/original/11c99f092d112a82.png)
5. メディアプールにドラッグされた素材は編集で使用できます。

素材を保存するフォルダを Bin と呼びます。この時、デフォルトではマスター Bin に保存されてしまうので、自分のルールに沿って新しい Bin を作成して保存します。素材フォーマット別に Bin を作成すると管理しやすいと思います。例えば GoPro や Drone などです。

プロジェクト内の Bin に存在しないクリップは例えタイムラインで使用していてもメディアオフラインになってしまいます。使用する素材は必ず Bin に残すようにしてください。

メディアプールへのドラッグは上位階層のフォルダごとドラッグすると中にある素材だけを取り込むことが出来ます。（テキストやサムネイルデータなどは除外される）

### Windows 10 で H.265/HEVC の動画ファイルを読み込む

iPhone や GoPro で撮影した HEVC 動画を Windows 10 では読み込めないことがあります。そのような場合は Microsoft Store から HEVC コーデックを別途インストールしてください。

- [デバイス製造元からの HEVC ビデオ拡張機能 を入手 - Microsoft Store ja-JP](https://www.microsoft.com/ja-jp/p/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E8%A3%BD%E9%80%A0%E5%85%83%E3%81%8B%E3%82%89%E3%81%AE-hevc-%E3%83%93%E3%83%87%E3%82%AA%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD/9n4wgh0z6vhq)（無料）

参考：[Windows10でH265(HEVC)動画を再生する - 記憶は人なり](https://wave.hatenablog.com/entry/2018/09/13/080900)

### 静止画ファイルの取り込み時の留意点

.jpg や .png などの静止画ファイルを複数取り込むときに、ひとつのクリップとしてしか認識しない場合があります。これはアニメーション制作向けの連番ファイル機能がデフォルトで有効になっているためです。

ファイル名の末尾に数字があると連番と認識し、ひとつのクリップにまとめてしまいます。

対策としては、右上にある ･･･ をクリックし「個々のフレームを表示」にチェックをつけます。これで1ファイル1クリップとして認識します。

![個々のフレームを表示](https://mstdn.guru/system/media_attachments/files/000/640/478/original/09588c8cd03064ac.png)

取り込む静止画ファイルは必ずしもプロジェクトの解像度と一致しないかもしれません。それらはプロジェクト設定のイメージスケーリングで設定されている項目にしたがって取り込まれます。基本的にはデフォルトの 最長辺をマッチ を選んでおけば間違いありません。

![入力スケーリング](https://mstdn.guru/system/media_attachments/files/000/640/477/original/be9543e897e694e3.png)

* センタークロップ: リサイズなし<br>オリジナルの解像度を維持します。
* 最短辺をマッチ: 他をクロップ<br>画像の短辺に合わせます。長辺の上下左右のいずれかがクロップされます。
* 最長辺をマッチ: 黒帯を挿入（デフォルト）<br>画像の長辺に合わせます。隙間は黒で埋められます。
* 全辺をマッチ: 縮小/拡大<br>プロジェクトの大きさ(主に16:9)に変形します。

あらかじめ静止画ファイルをプロジェクトと同じ解像度(縦横サイズ)で作成しているなら、どれを選んでも影響はありません。素材集や Web のフリー素材を使用するときに留意してください。

### 素材フォルダを変更するには

編集を始めた後に素材を保存しているフォルダを移動してしまうとすべての素材はメディアオフラインになってしまいます。ビュアー上ではまだ映像が見えているかもしれませんが、これはキャッシュです。

元の階層に戻すか、ソースフォルダーを変更... を使用して新しいフォルダを指定してください。

![ソースフォルダを変更](https://mstdn.guru/system/media_attachments/files/000/637/963/original/5d78757a515b52d3.png)

![フォルダを変更](https://mstdn.guru/system/media_attachments/files/000/637/964/original/8ddc5fb281ab72be.png)

クリップ数が多い場合には再認識するまで暫く時間が掛かる場合があります。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# VLOG編集基礎講座

![VLOG編集基礎講座](https://mstdn.guru/system/media_attachments/files/000/244/831/original/ac5650066d53a14e.jpeg)

全部見せます Davinci Resolve 15によるVLOG編集講座ライブ - YouTube<br>https://www.youtube.com/watch?v=rSHQXU8s4js

## 基礎講座 目次

* [0:08:00](https://youtu.be/rSHQXU8s4js?t=8m) - DaVinci Resolve の紹介
* [0:13:20](https://youtu.be/rSHQXU8s4js?t=13m20s) - SDカードの取り込みについて
* [0:26:15](https://youtu.be/rSHQXU8s4js?t=26m15s) - DaVinci Resolve について前知識
* [0:32:13](https://youtu.be/rSHQXU8s4js?t=32m13s) - 別名でプロジェクトを作る
* [0:36:56](https://youtu.be/rSHQXU8s4js?t=36m56s) - タイムライン編集 基本操作
* [0:41:37](https://youtu.be/rSHQXU8s4js?t=41m37s) - 素材読み込みからのタイムライン編集
* [0:45:52](https://youtu.be/rSHQXU8s4js?t=45m52s) - タイムライン操作のキーボードショートカット
* [1:11:18](https://youtu.be/rSHQXU8s4js?t=1h11m18s) - カラーグレーディング編集 基本操作
* [1:25:09](https://youtu.be/rSHQXU8s4js?t=1h25m9s) -【秘伝のタレ】映像ノイズキャンセル（有償機能）<br>　　　　　![暗所ノイズ対策](https://mstdn.guru/system/media_attachments/files/000/308/149/original/cfedffa22bb88c5a.png)
* [1:27:05](https://youtu.be/rSHQXU8s4js?t=1h27m5s) - カラーグレーディング編集 その２
* [1:40:23](https://youtu.be/rSHQXU8s4js?t=1h40m23s) - トイレ休憩（７分）
* [1:47:43](https://youtu.be/rSHQXU8s4js?t=1h47m43s) - カラーグレーディング編集 その３
* [1:52:38](https://youtu.be/rSHQXU8s4js?t=1h52m38s) - カラー波形パレットの見方
* [2:01:47](https://youtu.be/rSHQXU8s4js?t=2h1m47s) - Fairlight（フェアライト）による音声編集
* [2:05:02](https://youtu.be/rSHQXU8s4js?t=2h5m2s) - 書き出しエンコード設定
* [2:08:49](https://youtu.be/rSHQXU8s4js?t=2h8m49s) - 質問タイム
* * [2:13:07](https://youtu.be/rSHQXU8s4js?t=2h13m7s) - 映像ノイズキャンセルのおさらい
* * [2:18:12](https://youtu.be/rSHQXU8s4js?t=2h18m12s) - レンズ歪曲収差補正（有償機能）
* * [2:20:54](https://youtu.be/rSHQXU8s4js?t=2h20m54s) - GoPro 素材の映像補正
* [2:27:48](https://youtu.be/rSHQXU8s4js?t=2h27m48s) - 作った自分のカラグレを保存
* [2:31:53](https://youtu.be/rSHQXU8s4js?t=2h31m53s) - 終わり
* [2:32:31](https://youtu.be/rSHQXU8s4js?t=2h32m31s) -【おかわり】サチュレーションMAX技法
* [2:35:49](https://youtu.be/rSHQXU8s4js?t=2h35m49s) - 散財ライブ

## DaVinci Resolve 講座 (2018.11.10)

* [3:41:35](https://youtu.be/rSqQW4-JT08?t=3h41m35s) - BMPCC4K データの吸い出し
* [3:54:50](https://youtu.be/rSqQW4-JT08?t=3h54m50s) - カラグレ講座
* [3:59:20](https://youtu.be/rSqQW4-JT08?t=3h59m20s) - カラグレオペレーションの例<br>　　　　　まず3ノードを追加（Alt+S）<br>　　　　　1つ目、ホワイトバランスの調整<br>　　　　　2つ目、カーブでコントラストを調整<br>　　　　　3つ目、LUTは後段にかける<br>　　　　　4つ目、シャープネスは最後にかける<br>　　　　　マウスクリックでカラグレを他のカットに適用
* [4:05:49](https://youtu.be/rSqQW4-JT08?t=4h05m49s) - タイムラインの書き出し<br>　　　　　DNxHRで書き出すと爆速いける
* [4:09:14](https://youtu.be/rSqQW4-JT08?t=4h09m14s) - ffmpegで再エンコード

## ドリカフェ店長の DaVinci Resolve 16 編集講座 (2019.7.28)

* [1:06](https://www.youtube.com/watch?v=nACsmvzmiEU&t=66s) - タイムラインへの入れ方<br>　　　素材を時系列で並べて一括でタイムラインに突っ込む
* [2:01](https://www.youtube.com/watch?v=nACsmvzmiEU&t=121s) - キーボードショートカット編集
* [4:43](https://www.youtube.com/watch?v=nACsmvzmiEU&t=283s) - アジャストメントレイヤを使用した魚眼補正<br>　　　調整レイヤーに対して補正効果を適用すると、下のクリップに一括適用できる<br>　　　エフェクトライブラリ > ツールボックス > エフェクト > 調整クリップ
* [6:27](https://www.youtube.com/watch?v=nACsmvzmiEU&t=387s) - AIカラコレ + ドリカラグレ
* [11:05](https://www.youtube.com/watch?v=nACsmvzmiEU&t=665s) - Vocal Rider + iZotope RX7 Advanced
* [17:11](https://www.youtube.com/watch?v=nACsmvzmiEU&t=1031s) - 軽いテキスト字幕<br>　　　テキスト は CPU で処理、Text+ は GPU で処理する<br>　　　強い GPU を持っているなら Text+ を使った方がパフォーマンスが良い

### AIカラコレ + ドリカラグレの詳細

AIカラコレの効果を視覚的に確認するためにスコープウィンドウを表示します。このスコープは、波形パネルの拡大ボタンやメニューから表示できます。（ワークスペース > ビデオスコープ > オン）

まず、CIE 1931 xy を表示しましょう。場所は任意ですが、この映像では右下に表示しています。ここで Rec.709 カラースペースの色域を確認できます。この三角形の色域をどれだけ使えるかがカラリストの腕の見せ所なのです。

![スコープウィンドウ](https://mstdn.guru/system/media_attachments/files/000/638/972/original/cc02667dedd8cb52.png)

AIカラコレを使用するには、カラーホイールパネルの左下にある A ボタン（自動バランス）をクリックします。

![カラーホイール](https://mstdn.guru/system/media_attachments/files/000/638/974/original/2beaae4b47adfbb4.png)

CIE 1931 xy を確認すると色域が拡大したことが分かります。このままでは色が濃いめに出てしまうのでお好みで色調整をしてください。

コントラストを落とすためにカーブパネルを表示します。

![カーブパネル](https://mstdn.guru/system/media_attachments/files/000/638/973/original/0b44dde4f6157c04.png)

スコープウィンドウのパレードを見ながら調整するといいでしょう。ここでパレードの設定を表示して「参照レベルを表示」にチェックします。最小値と最大値をビデオレベル範囲に設定します。10bit プロジェクトでは 64 〜 940、8bit プロジェクトでは 16 〜 235 です。

![パレード設定](https://mstdn.guru/system/media_attachments/files/000/638/971/original/d4349f92b167bbd1.png)<br>これはテストに出てきますので数値を覚えてください。

パレードに灰色の線が表示されるのでそれに合わせて、カーブの最小値と最大値を調整します。左下のポイントを上げ、右上のポイントを下げます。左上にある ![こいつ](https://mstdn.guru/system/media_attachments/files/000/639/294/original/23ddd9ee1fa274e7.png) こいつを上げ下げするだけでも範囲の調整が出来ます。

さらにカーブの真ん中を持ち上げれば明るく、下げれば暗くなります。しかし、ここでやり過ぎると完璧に使い切った色域が狭まってしまうので注意してください。

ソース：[ドリカフェ店長のDaVinci Resolve 16編集講座！（ノーカット） - YouTube](https://www.youtube.com/watch?v=nACsmvzmiEU)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# キーボードショートカット

キーボードショートカットをカスタマイズすることによって編集効率が向上します。自分がよく使う機能はメニューからいちいち選ばず、ショートカットにしましょう。メニューにある項目はすべてキーボードに割り当てることができます。

ショートカットは下記の手順でカスタマイズします。

1. DaVinci Resolve > キーボードのカスタマイズ... を開く<br>![キーボードをカスタマイズ](https://mstdn.guru/system/media_attachments/files/000/639/089/original/64ec7e237183dcee.png)
2. 割り付けたいコマンドを検索して、キーを入力するとアサインされます。<br>![アサイン手順](https://mstdn.guru/system/media_attachments/files/000/639/091/original/a8e1abbad2fe0da1.png)

各キートップをクリックすることで機能の逆引きも可能です。

作成したキーボードレイアウトは新規プリセットとして保存し、右上の ･･･ からプリセットを書き出ししてバックアップするようにしてください。

![プリセット保存](https://mstdn.guru/system/media_attachments/files/000/639/092/original/700f3711efcbd270.png)

### カスタマイズの一例

* Ａ：タイムライン縮小<br>　　すべてのコマンド > 表示 > ズーム > 縮小
* Ｓ：タイムライン拡大<br>　　すべてのコマンド > 表示 > ズーム > 拡大
* Ｄ：タイムラインの全体を表示（ウィンドウに合わせる）<br>　　アプリケーション > 表示 > ズーム > ウィンドウに合わせる
* Ｆ：次のクリップに進む<br>　　アプリケーション > 再生 > 次のアイテム > クリップ/編集点
* Ｇ：前のクリップに戻る<br>　　アプリケーション > 再生 > 前のアイテム > クリップ/編集点
* Ｈ：編集点を追加（Add Edit）<br>　　アプリケーション > タイムライン > クリップを分割
* Ｃ：自動カラー<br>　　アプリケーション > カラー > 自動カラー
* Ｑ：ポジションより前の部分を削除（先頭を再生ヘッドの位置へ）<br>　　アプリケーション > トリム > リップル > 先頭を再生ヘッドの位置へ
* Ｗ：ポジションより前の部分を削除（末尾を再生ヘッドの位置へ）<br>　　アプリケーション > トリム > リップル > 末尾を再生ヘッドの位置へ
* Ｕ：アンドゥ（取り消し）<br>　　アプリケーション > 編集 > 取り消し

タイムラインの拡大縮小およびウィンドウに合わせるショートカットはとても良く使います。

![えぎょの必須](https://mstdn.guru/system/media_attachments/files/000/639/094/original/7160d1ffa2db0d4b.png)

### 重要なデフォルトショートカット

* Ｊ：逆再生
* Ｋ：停止
* Ｌ：再生<br>（ＪまたはＬを2回押しで倍速再生、さらに押すと4倍速再生）

すべてのビデオ編集アプリで使えると言えるショートカット。YouTube でも JKL を使用することで似た機能があります。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 編集素材の最適化

編集するメディアを最適化することで動作が重くなる素材も軽くなり、編集しやすくなります。環境や素材・フォーマットによっては最適化メディアがない方がレスポンスが軽いことがありますので、まずは普通に編集して、重いと感じたら最適化メディアを試してみましょう。

（Mac では H.264 の再生パフォーマンスがシステムとして特に最適化されています）

## 最適化メディアとレンダーキャッシュ設定

ファイル > プロジェクト設定...
* マスター設定 > 最適化メディアとレンダーキャッシュ > <br>　最適化メディアの解像度：**オリジナル**<br>　最適化メディアのフォーマット：**ProRes 422 Proxy**<br>　レンダーキャッシュのフォーマット：**ProRes 422 Proxy**

![ドリキンの設定](https://mstdn.guru/system/media_attachments/files/000/243/437/original/cddd9ebaf615de32.png)<br>[注釈](https://mstdn.guru/@drikin/100485117361448143)

## 最適化メディアの解像度について<br>（自動選択よりも固定した方が品質は安定する...と思う）
* オリジナル：解像度を劣化させない
* 1/2 ハーフ：解像度を半分にする
* 1/4 クォーター：解像度を1/4にする（UHD なら FullHD 相当、FullHD なら 960x540）

解像度を小さくすればするほど編集は軽くなる。4K 素材でも 1/4 で最適化メディアを作れば編集はサクサク。オリジナルを使用するとその他の解像度よりデータ使用量が増えます。

## 最適化フォーマットについて

どのフォーマットを選ぶべきか

* 非圧縮はとても重い、選んではいけない。
* ProRes と DNxHR は上にあるほど高品質で重い。下にあるほど軽い。
* 軽い（標準）フォーマットは ProRes LT もしくは DNxHR LB です。<br>とはいえ、いずれもビットレートは フルHD で 100 Mbps 相当もあります。（UHD なら4倍）

![最適化メディアのフォーマット](https://mstdn.guru/system/media_attachments/files/000/243/496/original/cf5d3767b56187e4.png)

### Apple ProRes 422 LT
このコーデックは、ストレージ容量およびデータレートが限られている環境に最適です。ターゲットデータレートは、1920 × 1080、29.97 fps のソースで約 102 Mbps です。

参考：[Apple ProRes について - Apple サポート](https://support.apple.com/ja-jp/HT202410)

## 最適化メディアを生成

1. メディアプール上で映像素材をすべて選び、右クリックします。
2. 最適化メディアを生成 を選びます。<br>![最適化メディアを生成](https://mstdn.guru/system/media_attachments/files/000/437/020/original/954d878397ee7a51.png?1550628540)
3. 処理が完了するまで待ちます。
4. 再生メニューから 最適化メディアがある場合は使用 にチェック（デフォルトで有効）<br>![最適化メディアがある場合は使用](https://mstdn.guru/system/media_attachments/files/000/437/021/original/e772b7f556318018.png?1550628545)

最適化メディアは環境設定で指定しているメディアストレージに保存されます。ストレージの空き容量に不安がある場合には編集後、適宜「最適化メディアを削除...」から削除します。最適化メディアの削除はプロジェクト単位です。編集が長期にわたると推定される場合ではプロジェクトを分けましょう。

## 4K編集のフォーマットの一例

大量の4K素材があったとしてもタイムラインフォーマットを変更したり、素材を最適化することでスペックの低いマシンでも編集できるように設定できます。これらはタイムライン設定から、いつでも切り替えることが出来ます。

（パフォーマンスにより切り替え）

* タイムライン解像度：**3840 x 2160 Ultra HD** または **1920 x 1080 HD**
* タイムラインフレームレート：29.97 フレーム/秒（素材を取り込むと固定される）
* 再生フレームレート：29.97 フレーム/秒（下記、ビデオフォーマットに依存）
* ビデオフォーマット：**UHD 2160p 29.97** または **HD 1080p 29.97**

また、最適化メディアも FullHD 相当で作成します。

* 最適化メディアの解像度：**1/4**
* 最適化メディアのフォーマット：ProRes 422 Proxy
* レンダーキャッシュのフォーマット：ProRes 422 Proxy

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 素材を管理するクリップカラー

クリップカラーは Bin やタイムライン上でどのようなクリップなのかを一目で判別するための機能です。クリップカラーを利用することで様々な編集方法に対応しやすくなります。クリップカラーの管理法は人それぞれです。自分の編集しやすい方法をクリエイティブしてください。

クリップカラーは Bin にあるクリップを右クリックしてメニューからつけることが出来ますが、ショートカットキーを設定すると便利です。

![クリップカラー](https://mstdn.guru/system/media_attachments/files/000/436/135/original/2e5991efbb68d5e0.png?1550549535)

このクリップカラーを利用する一例として、収録した素材の中から喋ってるシーンだけを抽出しやすくする編集方法を紹介します。

1. 下記クリップカラーのショートカットを任意のキーに割り付ける<br>DaVinci Resolve > キーボードのカスタマイズ... を開く
2. メニューの右側にある空欄を選んで任意のショートカットキーを記録させることが出来ます。<br>すべてのコマンド > メディアプール > クリップカラー > オレンジ<br>![キーを割り付け](https://mstdn.guru/system/media_attachments/files/000/436/134/original/41e826dc8cb9180b.png?1550549528)
3. Binにすべての素材をドラッグして保存する
4. Binはリストビューにする
5. ビンコラムを右クリックしてコラムを最小限にする<br>並び順：クリップ名、クリップカラー、長さ<br>![ビンコラムメニュー](https://mstdn.guru/system/media_attachments/files/000/436/136/original/c9b9726b0e08ca46.png?1550549561)
6. クリップをクリップ名（または時系列）で並べる
7. Binの最初から適当なクリップを開いてビューアに映像を読み込む
8. ビューアメニュー（…）から クリップ全体のオーディオ波形を表示 を選ぶ<br>![波形を表示](https://mstdn.guru/system/media_attachments/files/000/436/137/original/bd1577514bd5daf7.png?1550549569)
9. 波形をみながら「喋ってるクリップ」を判別する
10. それが喋ってるクリップなら **Binのクリップを再度クリック** して、クリップカラーをつける（ショートカットキーを使用）

喋ってるシーンだけをタイムラインに並べて編集するだけで最小限のシンプルな VLOG を作成出来ます。これが基本的な動画の基盤となります。ここからいろいろな要素を加えてあなたらしい動画を完成させてください。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 別録り音声との自動同期

音声同期するにはビデオクリップと音声クリップ(.wav)を同時に選択して、右クリックすると オーディオの自動同期 のメニューが出てきます。<br>注意：複数クリップはうまくいかないかもしれません。1クリップペアずつ行いましょう。
* 波形に基づいて同期<br>ビデオクリップの音声を、同期したWaveファイルに置き換えます
* 波形に基づいて同期してトラックを追加<br>ビデオクリップに同期したWaveファイルをオーディオトラックに追加します(A2)

この操作はクリップをタイムラインにのせる前に、メディアかエディットのビン内で行います。

![メディアとエディット](https://mstdn.guru/system/media_attachments/files/000/437/022/original/a773fb0bc09238fd.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# モノラルで収録した音声をステレオに分ける（トラックごと）

マイクで収録した音声ファイルは1チャンネルのモノトラックであることが多いです。その音声をそのままタイムラインに使うと L(左側) のみ音声が流れる状態になってしまいます。このようなモノトラックは Fairlight で LR どちらからも聞こえるように調整できます。

マイクで収録した音声ファイルは BGM などのステレオクリップがあるトラックと同じトラックには置かず、調整を行うために専用のオーディオトラックを用意してそちらにおきます。

![ミキサーのパン](https://mstdn.guru/system/media_attachments/files/000/506/906/original/64769ef04bca8706.png)

1. Fairlight ワークスペースを開き、ミキサーを表示させる。
2. L チャンネルしかないオーディオトラックのパンをクリックして開く。
3. オーディオパンウィンドウのスプレッドを最大(FULL)から最小(PNT)にする<br>![オーディオパン](https://mstdn.guru/system/media_attachments/files/000/506/907/original/51889391bc1dd98e.png)

左右に分かれていた音源が中央に集まって左右のスピーカーから音がなるようになります。

![アニメーション](https://lh3.googleusercontent.com/9oZ4vANu5bxB4NkJnLKuUomnBct1oI5x9Aluo5HsQNOUZf28iDYkGvyfU5ULyv9v6C1Q-nUZC4o1E7iqmPaba-MwQLBAXRyBFX-R2V5KtgX9HRqqOBEAcfh6xnrsRsUfz5PvEQzohQU63mDxVl29CmkKDyfM_5NWWR2dpQsijxtkNt0JCJspjEygLoGxDE1ikFVnLsacye3rhWN3Q-a7X42r_S7GYjf6GDh0ZHfDb1sloAca7Aew7_n3dIbyTD4GMGHGJUhpIBTz4MIj7ieB1ZuDryEg9mTv9YHaOGqB1J4tn6JS4mEfvQEUFqbw5konr5md6QogXx5HGG1WlBDTCpzxgKIJWNlHp-gaq9uLauJkvMyrGgl6RoYOPfhXZohRdX3C8v20LPNOhXE0_k30gjnBqOruzMUL81y0nQBwUVLu3vohOj4m_bVr3Ok5IMcY2eZwA439RLzuGTXmKqvcs8CxU0TDr1h51dqpvltc3-_7pubbJfRu0WFeTVb8toceT00nWysS65miaGYFOPU2Rq18PEE8lTGSkZStml64U_BCbav6_G4MvRU6AyyB0xpDpz0LMgM5BrSu3dKrj1AwfXoBOpm7psgNFcWtzog9yDvt71Azo7p-dgEV8oxXguTp4_pZ3ezAdOjQL5xPrkaEBh4aCltsOEfjgeHwno5ePUu4w45sz-R6YxmqvZDRsKL3tN7B3RebMlhQ5qiB5HDuIWGwVQ=w368-h284-no) 

ソース：[モノラルで収録した音声をステレオに分ける方法](https://vook.vc/n/648)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# AIカラグレ（自動カラーコレクション）

DaVinci Resolve 16 以降では、DaVinci Neural Engine と呼ばれる AI を利用した自動カラーコレクションを利用することが出来ます。（無償版でも！）自動カラー機能は、カット・エディット・カラーのいずれのワークスペースでもメニューから使用出来ます。

1. 自動カラーを適用させたいクリップを選択（複数クリップを選び、一括適用も可能）
2. カラー メニュー から 自動カラー を選択<br>![AIカラグレ](https://mstdn.guru/system/media_attachments/files/000/637/992/original/6e87f786af015a26.png)
3. 最適な色味になるようにクリップが調整されます。

これは選んだクリップごとに処理を行います。

適用されたカラーコレクションを処理前のクリップと比較するには、ビュアー右上の「カラーグレードとFusionエフェクトをバイパス」（⇧Ｄ）機能を利用してください。

![バイパス機能](https://mstdn.guru/system/media_attachments/files/000/637/993/original/9d513787e4305cfd.png)

複数のクリップを複数選択して実行すると雰囲気の異なるシーンも同じ調整値を一括で使ってしまい色調整しきれない場合があるので、1クリップずつ、またはシーンが同じクリップを一括で調整すると良いです。

自動カラーの結果に満足出来ないときは、カラーワークスペースに移動して ノードグレードをリセット してから再び「自動カラー」してみてください。

AIカラグレしたクリップは後処理として、

![後処理](https://mstdn.guru/system/media_attachments/files/000/638/444/original/591f1935e2bc9f25.png)

DR15 以前の「自動カラー」機能に戻したい場合は、環境設定 > ユーザー > カラー にある「レガシー自動カラーを使用」をチェックします。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 映像の手ブレ補正（クリップごと）

手持ちで撮影した映像クリップは簡単に手ブレ補正処理することができる

1. 補正したいクリップを選ぶ
2. 編集画面右上の インスペクタ から「スタビライゼーション」をダブルクリックして内容を表示<br>![NEW手ブレ補正設定](https://mstdn.guru/system/media_attachments/files/000/637/897/original/3274f0baba03965f.png)
3. 基本的には設定内容を変更せず、そのまま「スタビライズ」をクリック
4. 映像解析が行われます。
5. 解析が終わると手ブレ補正されたクリップになります。

このスタビライザーを適用するならカット編集をする前に実行するといいかもしれない。同じシーンを細かくカット編集した後に手ブレ補正処理を実行するとクロップ状況によって特定のカットだけ妙に拡大されたりするかもしれない。

なお、同じ処理をカラーワークスペースでも行うことができる

1. カラーワークスペースを開く
2. UIの中央にある トラッカー を選ぶ
3. ・・・の真ん中を選ぶ
4. トラッカーエリアの設定（すべてデフォルト）<br>　クロップ比率：0.50<br>　スムース：0.25<br>　カメラロック：無効<br>　ズーム：有効<br>　遠近
5. スタビライズをクリック
6. 処理を待ちます。（クリップの実時間程度）

![映像の手ブレ補正](https://mstdn.guru/system/media_attachments/files/000/243/687/original/92df93bcf90ee12c.png)

適用された手ブレ補正を処理前の映像と比較するには、このツールの スタビライザーをバイパス を選ぶと無補正状態と比較ができる

参考：[驚異のGPU手振れ補正 Davinci Resolve 15がスゴイ！ (ケントさんも出るよ) #498 [4K] - YouTube](https://www.youtube.com/watch?v=9cprAH0Feks)

注釈：![注釈](https://mstdn.guru/system/media_attachments/files/000/453/275/original/c61aad3e9c909b12.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 簡易ぼかし

1. クリップのぼかしを入れたい範囲で編集点を追加
2. 切り抜いた範囲を上のトラック(V2)に複製（オプションキーで）
3. クロップを使い、ぼかしたい範囲を決める
4. カラーワークスペースに移動
5. V2トラックのカットを選択する
6. ブラーツールを選ぶ
7. ブラー範囲を最大に設定

これで簡易的なぼかしが出来る

手順 6〜7 の代わりに OpenFX のライブラリからモザイクを選ぶことも出来る<br>あらかじめぼかしスチルを作っておけば、複数のV2カットをグループに入れるだけでOK<br>トラッカーを利用することも出来る

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 映像ノイズリダクション関連（有償機能）

* モーションエフェクト > 時間的ノイズ除去<br>フレーム数：２<br>動き推定：速度優先（デフォルト）<br>動きの範囲：中（デフォルト）
* モーションエフェクト > 時間的しきい値<br>輝度：100.0（最大）<br>クロマ：100.0（最大）<br>動き：50.0（デフォルト）<br>ブレンド：0.0（デフォルト）

### 設定例

![設定例](https://mstdn.guru/system/media_attachments/files/000/686/114/original/928ddb2057106684.png)

注意：適用するととても重い

### コメント

![映像ノイズリダクション](https://mstdn.guru/system/media_attachments/files/000/637/664/original/9929f4ddf4e28924.png?1564366012)

![せいぜい](https://mstdn.guru/system/media_attachments/files/000/686/117/original/f8bfb846911cef56.png)

![薄くかけよう](https://mstdn.guru/system/media_attachments/files/000/686/115/original/d3964d9f6cfed9a1.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# VLOG 向け音声補正

音声のクオリティは映像のクオリティと同じぐらい重要です。音声のクオリティが良いことで聴きやすい映像作品となり、VLOG を聴き続けてもらうことができます。一般的に音声の加工(補正)は次の順に行います。

1. 音量調整（ノーマライズ）
2. ノイズ除去（ノイズリダクション）
3. 音声を目立たせる

### 音量の確認とオーディオ波形

音量を調整するために視覚的に調整できるようにメーターを出して編集するようにしましょう。<br>右上の ミキサー をクリックし、表示されるパネルを メーター に切り替えます。

![ミキサー](https://mstdn.guru/system/media_attachments/files/000/641/647/original/0f0a882ff2083eb2.png)　![メーター](https://mstdn.guru/system/media_attachments/files/000/641/648/original/ff4438a110bbcf0f.png)

一般的にはメーターに表示される赤いところを飛び出ないように音量を調整します。ピーク時では多少飛び出てもOKです。

![ピーク越え](https://mstdn.guru/system/media_attachments/files/000/641/649/original/802a49933f5ca567.png)

タイムラインのクリップに表示された波形をみて調整することができます。ここの白い線を上げ下げすることでクリップ全体の音量を調整することができます。波形が白い線を越えないように調整することでいい感じの音量になります。

![音量調整](https://lh3.googleusercontent.com/tPhyL-kk-Dff-IxR_zyX8c_pxlLT4WyE7cKUIF55i29y-xuOudOgDJMm1PV1X9pO_ANRPSgvju4fPd1-NC8n1_Rf_xH1TigbZYf5GGJd5ST-F0bDMyrzrSsc6UagGgEhAO1FA3PQejwxvUjh6BCz-NvmFtP7NiN-wdchNUOabckqZ_iSi4_0RZ0JBq5Qx49B8eeSpawwCHy1egnkfb3tYcB8lN5mq_resBpYhsV544Qf3nTfUmotKRmPA_8LSKLf_qmjgqc2sHlrk6yjnGZ4yUMcW6boHE3Ld8j1akaDkt0rOMjwotL7gSlr3sd8nr4rBydWBu9GgdBVScHTmCTje0zw2EvR7slGooH9yCwZoKqOZubAs1NqcXfLeAOSufUdSBf84IGKHm9RGMKztEvPQq2xOMUcWbRWv5AAB-I6DVcgd4CTsv7BMkEDNUUBOEIqy5L7EAaKAj2v1h9lhFshF_71st7JwSuXgby56-exRYyWmXHzR02TtFltJm9V1RschLhMwc2Ac2D9232sttWWj-SR76MRmz13AOprHz10tS6MAqGmlW-kl27O55l8vSDBzJD66BATGBCIjxFg-4ZvfGCPzSfqqEn92bCxYUOidMzfmqJEwLH4DooODO56Oq8qIUAjABWMO4dY-jZLWPfmesOi3y255bqfM8L6j2dYTULNVOL4z3HkYQ33348-V-k5_3-gywV1OaS91L-4rU6HaVqfLA=w186-h181-no)

同じ事が右上にある インスペクタ の クリップのボリューム から行えます。ここでは数値入力もできます。![リセット](https://mstdn.guru/system/media_attachments/files/000/641/653/original/51ccebeef674c492.png) をクリックすれば設定値をリセットできます。

![インスペクタの音量調整](https://mstdn.guru/system/media_attachments/files/000/641/650/original/b5aa4806420ee9fc.png)

### 音量の自動調整（ノーマライズ）

ひとつまたは複数のオーディオクリップの音量を自動調整する機能があります。タイムラインの全クリップ選択して オーディオレベルをノーマライズ(Normalize Audio Levels) すると全体でバランスしたままピーク持ち上げられます。

![オーディオレベルをノーマライズ](https://mstdn.guru/system/media_attachments/files/000/641/651/original/aa55d7882740249f.png)

設定値はデフォルトで問題ありません。DR16 から複数のラウドネス基準に対応するためにモードが追加されました。

![ノーマライズ設定](https://mstdn.guru/system/media_attachments/files/000/641/654/original/01b9d16a25748e42.png)

* ノーマライゼーションモード：Sample Peak Program
* ターゲットレベル：-9.0 dBFS
* レベル設定：相対 または 個別<br>相対は選んだ範囲の音量全体のバランスをみて調整します。<br>個別を選ぶと複数のクリップを選んでいても1クリップずつ調整します。

ノーマライズを実行したら音量が適正か聴いて確かめることが重要です。必要に応じて個別に音量を調整してください。

![音声自動調整](https://mstdn.guru/system/media_attachments/files/000/243/440/original/3d2a9be86b25bdf6.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 音声を整えて聴きやすくする

すべてのクリップの音量を調整できたところで、さらなるクオリティをアップさせるために Fairlight でプラグインを適用してみましょう。

### ▼ 基本機能（トラックごと）

Fairlight ワークスペースを開き、ミキサーを表示させる。

![FairlightFX](https://mstdn.guru/system/media_attachments/files/000/243/468/original/3b6c2c8e302183ba.png)

* エフェクト > FairlightFX > Noise Reduction<br>　左上のプルダウンから Reset Noise Profile を選ぶ。<br>　Auto Speech Mode ：有効<br>　（設定値はデフォルトから変えない）<br>　![Noise Reduction](https://mstdn.guru/system/media_attachments/files/000/243/469/original/7f1af00535f1a14e.png)
* エフェクト > FairlightFX > Vocal Channel<br>　High Pass：有効<br>　Compressor：有効<br>　（設定値はデフォルトから変えない）<br>　![Vocal Channel](https://mstdn.guru/system/media_attachments/files/000/243/470/original/a2286ca26a8f57e1.png)

音声があまりにも壊れる場合は Noise Reduction を外してみる。

参考：[動画編集で使える3つの小技 #DavinciResolve #559 #4K #α7III - YouTube](https://www.youtube.com/watch?v=tkJ6dlSVZkE)

### ▼ 有償プラグイン（トラックごと）

有償のプラグインを使用することで、さらにクオリティをアップさせることができます。ここでは Waves の NS1 と Vocal Rider を紹介します。

* [Automatic Noise Suppression Plugin – NS1 | Waves](https://www.waves.com/plugins/ns1-noise-suppressor) <br>$149 → $44.99 (特価時)
* [Vocal Rider Plugin | Waves](https://www.waves.com/plugins/vocal-rider) <br>$249 → $44.99 (特価時)

プラグインはブラックフライデーやサイバーマンデーなどで安くなります。<br>インストール方法は[後述の項目](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#waves-%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)をご参照ください。

Fairlight ワークスペースを開き、ミキサーを表示させる。

* エフェクト > VST > NS1 Stereo<br>　値を 20 に設定
* エフェクト > VST > Vocal Rider Stereo<br>　Load > Loud Vocal を選ぶ

### 参考：【2019年度版】全部見せます Davinci Resolve でVLOG編集ライブ

![編集ライブ](https://mstdn.guru/system/media_attachments/files/000/802/655/original/67761de1b7e8ba4b.jpg)<br>1:52:16 〜 [https://www.youtube.com/watch?v=juIHYurrzUA&t=1h52m16s](https://www.youtube.com/watch?v=juIHYurrzUA&t=1h52m16s)

![ほんとにオススメ](https://mstdn.guru/system/media_attachments/files/000/802/653/original/053bdf8ca6418d14.png)

![がんばらないで](https://mstdn.guru/system/media_attachments/files/000/802/570/original/3a5969726b376378.png)

![やりかた](https://mstdn.guru/system/media_attachments/files/000/802/654/original/9a1e2a1d4fef5ee9.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 最終成果物を書き出す（4Kも可能）

編集が終わったら早速書き出しです。現在のバージョンではカットワークスペースからクイックエクスポートを使用して各種フォーマットやサービスに簡易的に出力できます。

1. カットワークスペースに切り替える
2. 右上の クイックエクスポート をクリック
3. プリセットを選び、書き出し をクリック

この機能は時間がないときにすぐ YouTube に投稿したいときや、他の人にプレビュー用のファイルを作りたいときに便利です。しかし、クイックエクスポートでは細かい設定を変更することは出来ません。

### デリバーワークスペースの使い方

ここでは最も一般的なデリバーワークスペースを使用する方法を説明していきます。

1. 編集が終わったらデリバーワークスペースを開きます。

2. UIの真ん中にある レンダー(書き出す範囲) で「タイムライン全体」を選びます。<br>この時に「イン/アウトの範囲」を選ぶこともできます。<br>![レンダー範囲](https://mstdn.guru/system/media_attachments/files/000/640/361/original/6872060877262555.png)

書き出す方法は色々あるけれど YouTube は実は ProRes をそのままアップロードできます。高画質アップロードを目指すなら下記の方法で ProRes 書き出しも試してみてください。

3. 左側のレンダー設定エリアで カスタムプリセット を選びます。

4. フォーマット：QuickTime、コーデック：Apple ProRes 422 LT を選びます。

参考：コーデックは **最適化メディアのフォーマット** と同じにすると下記のオプションにより、書き出し時間を短縮できます。最適化メディアを使用していない場合や出力コーデックが最適化メディアと異なる場合は無効にしてください。

5. 詳細設定 > 最適化メディアを使用：**有効**（デフォルトでは無効）<br>これにより編集で使用した既にある最適化メディアをそのまま QuickTime にリラップします。変換速度が超速くなります。最適化メディアの解像度を「オリジナル」にしていない場合は画質が劣化しますので、このオプションを有効にすることは推奨されません。

6. 詳細設定 > レンダーキャッシュしたイメージを使用：有効 または 無効<br>（上記理由と同じ）
7. レンダー設定の **解像度** と **フレームレート** がプロジェクトと同じか再度確認します。<br>もし異なる場合は変換に時間が掛かり品質も低下します。
8. レンダーキューに追加 をクリックします。
9. 右側のレンダーキューエリアで レンダー開始 をクリックします。<br>中央画面の上部に処理スピードがフレームレートで表されます。29.97 プロジェクトなら 60 以上の値が出ていれば倍速処理されています。

書き出された ProRes ファイルはとてつもなくサイズがでかいです。少なくとも数GB。YouTube にアップロードできるファイルの最大サイズは、128 GB または 12 時間のいずれか小さい方です。128 GB を超えてしまったらタイムラインの長さを短くするか、別のコーデックを指定します。

参考：[15 分を超える動画のアップロード - パソコン - YouTube ヘルプ](https://support.google.com/youtube/answer/71673?hl=ja&co=GENIE.Platform%3DDesktop&oco=0)<br>参考：[YouTube でサポートされているファイル形式 - YouTube ヘルプ](https://support.google.com/youtube/troubleshooter/2888402?hl=ja)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 4K出力の品質を保つ注意点

4K素材を編集するとき、4K タイムラインを作成すると編集作業がとても重くなりコンピュータに負荷をかけ、編集パフォーマンスの低下を招きます。そのようなときは 1920 x 1080 HD などの 2K タイムラインを作成する事によって負荷が減り、効率よく編集作業を行えます。

しかし、そのような 2K タイムラインを 4K フォーマット（例えば、H.264 の 3840 x 2160 Ultra HD）としてデリバーから出力を行うと複雑化された画像演算処理によってビデオ品質が保てないことがあります。

![品質比較](https://mstdn.guru/system/media_attachments/files/000/593/757/original/5f6cc6036d1da2c6.png)

DaVinci Resolve 16 では、レンダーキュー追加時に警告が表示されます。

![警告](https://mstdn.guru/system/media_attachments/files/000/640/376/original/f90b1ba8fa59ce53.png)

つまり、タイムラインよりアウトプットの解像度が高いと望み通りのクオリティが保てず、素材フォーマットに関係なくタイムラインの解像度が書き出しよりも低いと品質が下がります。

このような場合、品質を維持するには、編集作業のパフォーマンスをよくするために作成した 2K タイムラインを 4K タイムラインに切り替えてからレンダーキューに追加しましょう。

## タイムラインフォーマットの変更（DR16の新機能）
1. ビンの中に保存されているタイムラインを右クリック
2. タイムライン > タイムライン設定...
3. カスタム設定を使用 をクリック
4. フォーマット > タイムライン解像度 を 1920 x 1080 HD から **3840 x 2160 Ultra HD** に変更
5. モニター > ビデオフォーマット を HD 1080p 29.97 から **UHD 2160p 29.97** に変更
6. OK

![Edit Timeline](https://mstdn.guru/system/media_attachments/files/000/640/363/original/0366078000330207.png)

「基本設定を使用」の場合、プロジェクト設定のタイムラインフォーマットとビデオモニタリングの設定に依存します。

![ドヤドヤ](https://mstdn.guru/system/media_attachments/files/000/593/758/original/5b77c6f85fe2b8e6.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 高音質 VLOG 必見のデリバー出力設定

YouTube では下記の設定でアップロードすることを推奨しています。

* [アップロードする動画におすすめのエンコード設定 - YouTube ヘルプ](https://support.google.com/youtube/answer/1722171?hl=ja)
* [YouTube でサポートされているファイル形式 - YouTube ヘルプ](https://support.google.com/youtube/troubleshooter/2888402?hl=ja)

しかし、動画を出力するときに MP4 (.mp4) を使用するか、QuickTime (.mov) を使用するか悩みますよね。ここでは編集音質を保つために QuickTime として出力することを推奨します。

DaVinci Resolve のデリバーを使用して MP4 動画を出力するとき、オーディオコーデックは AAC しか選べません。このコーデックは圧縮形式となりますので音声に繊細な編集を行っていると一部の箇所でノイズになったり歪みが発生する場合があります。

![フォーマットMP4](https://mstdn.guru/system/media_attachments/files/000/630/448/original/c57ba251c4fcf4fd.png)　![コーデックAAC](https://mstdn.guru/system/media_attachments/files/000/630/449/original/ab3469e2f0c95267.png)

QuickTime を使用することによってオーディオコーデックに PCM を選ぶことが出来ます。このコーデックはリニアPCMとよばれ、得られたデータをそのまま記録するもので非圧縮品質になります。非圧縮ですが、映像データに比べて消費する容量は微々たるものです。

![フォーマットQuickTime](https://mstdn.guru/system/media_attachments/files/000/630/450/original/8c31c44684d15948.png)　![コーデックAAC](https://mstdn.guru/system/media_attachments/files/000/630/451/original/c6b6355171311306.png)

音質にこだわる VLOG やミュージックビデオを作成したときは積極的に PCM を利用していきましょう。

### 使用者の声
![わたさん](https://mstdn.guru/system/media_attachments/files/000/630/452/original/51fb0ed9e601be5d.png)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# サムネイル用の画像切りだし

編集した動画本編の一部を切り出してサムネイルの素材として利用する手順です。

1. デリバーワークスペースに切り替える
2. レンダー を イン/アウトの範囲 に切り替える<br>![レンダー範囲](https://mstdn.guru/system/media_attachments/files/000/630/857/original/1c1b5e26822084c7.png)
3. タイムラインの切り出したいポイントにポジションバーを移動する
4. キーボードショートカット I → O の順に押してサムネイル分の1フレームに In/Out を指定
5. ビデオの書き出しを フォーマット TIFF に変更する<br>![書き出しTIFF](https://mstdn.guru/system/media_attachments/files/000/630/858/original/bcf9e70c29d9327c.png)
6. レンダーキューに追加。書き出し先のフォルダを指定する。
7. レンダー開始

TIFF (.tif) のファイルが出力されるので Photoshop などで編集します。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# Daily VLOG プロジェクト管理の一例

1. プロジェクト名は日付・回数など連番可能にする（例：20180825#549）
2. プロジェクト内のマスターに、BGM・SE・Fav・Sozai ビンをそれぞれ作る<br>　・マスター：フォルダとタイムラインなどを保存<br>　・BGM：音楽ファイル<br>　・SE：効果音<br>　・Fav：テンプレート素材（ENDカード）など<br>　・Sozai：今回使う素材のすべて（ストレージフォルダの内容）
3. メディアワークスペース で素材を Sozai にドラッグ<br>（必要に応じて最適化メディアを作成）
4. マスター内にプロジェクト名と同じ名前でタイムラインを作成する
5. 編集する → フィニッシング → デリバー（終了）<br>　
6. 翌日、次回起動時、プロジェクトマネージャーを開く。
7. 現在のプロジェクトを右クリックして「別名で保存...」する
8. 別名をつけたプロジェクトを立ち上げて、Sozai 内のファイルをすべて削除<br>（必要に応じてマスター内の不要なタイムラインも削除。残しててもいい）
9. 念のためプロジェクト設定のフレームレートを確認
10. メディアワークスペース で新たな素材を Sozai にドラッグ<br>（必要に応じて最適化メディアを作成）
11. マスター内にタイムラインを作成する<br>（必要に応じてタイムラインを複製してもいい）
12. 編集する → フィニッシング → デリバー（終了）<br>　
13. 以下、繰り返し。

古いタイムラインを復活させたいなら新たなビンか Sozai に該当素材をドラッグすれば復活する。

### オプション：おすすめ設定
* ログイン時に前回のプロジェクトをロード：有効
* プロジェクトを開く際にすべてのタイムラインをロード：無効（デフォルト）

## 他のPCにプロジェクトを移行

ラップトップで軽く作ったプロジェクトをデスクトップに移行して編集を続行したい時や、作り途中のプロジェクトを出先でも編集したい場合にプロジェクトを移行することができます。

1. プロジェクトマネージャーから移行したいプロジェクトを右クリック
2. メニューから「アーカイブ...」を選ぶ
2. 保存先を選択
3. レンダーキャッシュ：無効、最適化メディア：無効、で OK をクリック<br>![アーカイブ](https://mstdn.guru/system/media_attachments/files/000/271/617/original/2c702821f6ce05ee.png)
4. 保存先に .dra というフォルダが作成される<br>　・.drp ファイル：プロジェクトの本体ファイル（タイムラインを含む）<br>　・MediaFiles：プロジェクト内のマスター以下に保存されたオリジナル素材など
5. これらのデータを何らかの手段で他のPCにコピー
6. 他のPCのプロジェクトマネージャーを開く
7. プロジェクトマネージャーの空いているスペース上で右クリック
8. メニューから「復元...」を選ぶ
9. .dra フォルダを指定する
10. プロジェクトマネージャー上にプロジェクトが作成される

プロジェクトはローカルのデータベースにコピーされます。Sozai については MediaFiles 内のファイルにリンクされているので、編集作業が終わるまで .dra フォルダを削除しないこと。

プロジェクトをまた元のPCに戻すことを考えているなら、復元したプロジェクトの名前を変更しておくと再アーカイブする時に混乱が少ない。

もし、外付けSSD(HDD)を持っていくことができるならプロジェクトを共有するより良い方法があります。

## 外付けにあるプロジェクトを共有する

外付けSSD(HDD)にデータベースを作成することで、プロジェクトを簡単に共有することができます。同じディスク内にメディアも保存しておくと便利です。

### 外付けにデータベースを作る

あらかじめ外付けにプロジェクト用の空のフォルダを作成する（例：Projects）

プロジェクトマネージャー > <br>　新規データベース > 作成<br>　・種類：ディスク<br>　・名前：shared（大文字不可）- 名称任意<br>　・保存場所：/Volumes/Green/Projects（空のフォルダを指定）- ファイルパスは任意<br>　名称未設定のプロジェクトを開く → 編集

### 他のPCでデータベースに接続する

プロジェクトマネージャー > <br>　新規データベース > 接続<br>　・種類：ディスク<br>　・名前：上記名称<br>　・保存場所：上記場所

これで外付けにあるプロジェクトがすべて復元される

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# DaVinci Resolve Studio

DaVinci Resolve Studio（有償版）は何ができるの？

![無償バージョンには制限があります](https://mstdn.guru/system/media_attachments/files/000/247/853/original/941bcab03c06355d.png)

![有償版比較](https://mstdn.guru/system/media_attachments/files/000/244/668/original/9d061ce666977836.jpg)

![H.264 decode](https://mstdn.guru/system/media_attachments/files/000/276/879/original/5e5191c2017ba747.png)

Windows 版で H.264 処理をする時に GPU が動いていないようなら下記の設定を確認してください。もしこの設定がない場合、有償版にアップグレードする必要があるかもしれません。<br>Mac 版では H.264 のハードウェア処理機能が無償版に搭載されています。

![GPU Setting](https://mstdn.guru/system/media_attachments/files/000/276/881/original/a98b1fd95d66bc1a.png)

## ライセンスキーに関するFAQ

* **一つのアクティベーションキーで何個のライセンスを有効にできますか？**<br>**2 個まで同時に有効にできます。** これはあくまで 1 人のユーザーにラップトップとデスクトップの両方で使ってもらうことを想定した仕様となります。3 個以上同時に有効にしようとすると、すでに有効にされている 2 つのライセンスが自動的に無効にされます。<br>　
* **アクティベーションキーをなくしたらどうすればいいですか？**<br>アクティベーションキーをなくしたら、再発行はできません。大切に保管してください。<br>　
* **マシンがクラッシュして再起不能になりました。どうしたらアクティベーションキーを復活させることができますか？**<br>新しいシステムに DaVinci Resolve Studio をインストールし、アクティベーションキーを入力します。もしすでに 2 ライセンスのリミットに達している場合には、新たにライセンスを有効にしたら、古いライセンスが 2 つとも無効になります。

[ライセンスキーに関するFAQ | Vook(ヴック)](https://v.vook.vc/n/741)

## DaVinci Resolve (無償版) から DaVinci Resolve Studio (有償版) への切り替え手順

1. DaVinci Resolve を終了
2. https://www.blackmagicdesign.com/jp/products/davinciresolve/ から Studio をダウンロード
3. 左下の「ダウンロードのみ」をクリック<br>![Download](https://mstdn.guru/system/media_attachments/files/001/208/437/original/790dae57c1051745.png)
4. Mac HD > アプリケーション > DaVinci Resolve > Uninstall Resolve.app を実行
5. Uninstall をクリック<br>![Uninstall](https://mstdn.guru/system/media_attachments/files/001/208/433/original/8169565d12e3e388.png)
6. DaVinci_Resolve_Studio_16.2.7_Mac.zip を展開
7. DaVinci_Resolve_Studio_16.2.7_Mac.dmg をマウント
8. Install Resolve 16.2.7.pkg を実行
9. インストールウィザードを実行
10. DaVinci Resolve を起動
11. 認証キー を入力し、認証をクリック<br>![Key](https://mstdn.guru/system/media_attachments/files/001/208/434/original/e0dc0d1128ac0ce4.png)
12. DaVinci Resolveを開始 をクリック

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 有用な日本語資料

細かい設定の意味や用語について再確認できる日本語資料はこちら。

![決定版ガイド DaVinci Resolve 15](https://mstdn.guru/system/media_attachments/files/000/410/741/original/9442efb38fd8bd0a.png)

* [DaVinci Resolve 15 – トレーニング | Blackmagic Design](https://www.blackmagicdesign.com/jp/products/davinciresolve/training)
* その他：[Resolve日本語解説書を公開します – yamaqblog](http://mount-q.com/yamaqblog/archives/429)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# ソフトウェアアップデート

最新のソフトウェアアップデートはサポートページから入手することが出来ます。

[サポートセンター | Blackmagic Design](https://www.blackmagicdesign.com/jp/support/family/davinci-resolve-and-fusion)

![最新ダウンロード](https://mstdn.guru/system/media_attachments/files/000/347/982/original/a39c0e6b5aa2d27b.png?1542181260)

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# Waves プラグインの使用方法

Waves プラグインを使用するには Waves Central アプリケーションから行います。下記の手順でプラグインを使う準備を行ってください。

1. Waves アカウントの作成<br>[https://www.waves.com/create-account](https://www.waves.com/create-account)
2. Waves アカウントにログイン<br>[https://www.waves.com/login](https://www.waves.com/login)
3. プラグインを購入
4. 自分のアカウントの My Products に製品が追加されているか確認<br>[https://www.waves.com/account/products](https://www.waves.com/account/products)<br>プラグインを国内で購入した場合は、シリアルナンバーが送付されてきます。シリアルナンバーは Register Products から入力することでアカウントに登録されます。<br>[https://www.waves.com/account/register](https://www.waves.com/account/register)
5. Waves Central のダウンロード<br>[https://www.waves.com/downloads/central](https://www.waves.com/downloads/central)
6. Waves Central アプリケーションを起動し、アカウントにログイン
7. My Products に表示されているプラグインを選び、Install and Activate をクリック

これでインストールとライセンスの適用が完了し、プラグインが使用できるようになります。

もし、プラグインを認識しない場合は、DaVinci Resolve > 環境設定... > システム > オーディオプラグイン を開き、VST プラグインフォルダが追加されていることを確認してください。（デフォルトで追加されています）

![VSTプラグイン](https://mstdn.guru/system/media_attachments/files/000/802/686/original/a9dfe1baf83fec9c.png)

プラグインのライセンスを外して他のコンピュータに移行したい場合は、Waves Central の Licenses タブから Connected Devices の Device (ハードディスク) を選び、Deactivate をクリックすることで端末に固定されたライセンスが解除されます。

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿

# 完全なアンインストール for macOS

アップデートなどで心機一転、クリーンな環境でスタートするための完全なアンインストール方法です。通常はインストーラのディスクイメージにあるアンインストーラを実行すれば問題ありません。

/Volumes/Blackmagic DaVinci Resolve/Uninstall Resolve.app

アップデートなどで再インストールする場合は、プロジェクト設定が飛んでるかもしれませんので必ず再確認！

## ゴミ(設定)ファイルのアンインストール

* /Library/Application Support/Blackmagic Design（ローカルプロジェクト含む）
* /Library/Preferences/Blackmagic Design
* ~/Documents/Blackmagic Design（DesktopVideo 関連フォルダ含む）
* ~/Documents/DaVinci Resolve
* ~/Library/Application Support/Blackmagic Design
* ~/Library/Preferences/com.blackmagic-design.DaVinciResolve.plist
* ~/Library/Preferences/com.blackmagic-design.DaVinciResolveWelcome.plist

＿　[▲ 戻る](https://github.com/drikin/guruwiki/wiki/DaVinci-Resolve-%E3%81%AB%E3%82%88%E3%82%8B-VLOG-%E7%B7%A8%E9%9B%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF#%E7%9B%AE%E6%AC%A1)　＿＿＿





