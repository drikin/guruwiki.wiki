# プロジェクトの初期設定

適切なプロジェクトの設定は編集環境のパフォーマンスの向上、最終成果物の品質向上に影響します。設定項目はファイルメニューの「プロジェクト設定...」または、UIの一番右下にある歯車アイコンから呼び出すことが出来ます。編集する前にぜひ設定項目を確認しましょう。

ファイル > プロジェクト設定...
* マスター設定 > タイムラインフォーマット > <br>　タイムライン解像度：**1920 x 1080 HD**<br>　タイムラインフレームレート：**29.97** フレーム/秒（素材を取り込むと固定される）<br>　再生フレームレート：29.97 フレーム/秒（下記、ビデオフォーマットに依存）
* マスター設定 > ビデオモニタリング > <br>　ビデオフォーマット：**HD 1080p 29.97**

タイムラインフレームレートと再生フレームレートは同じ値にすることで一番パフォーマンスが良くなります。29.97で編集するつもりなら収録の時点で29.97で撮影し、60pで編集するつもりなら59.94で撮影してください。（フレームレートが混在しても編集は可能です）

プロジェクトの設定は最終成果物に合わせて設定します。<br>4K60pの場合は下記が一般的です。
* タイムライン解像度：**3840 x 2160 Ultra HD**
* ビデオフォーマット：**UHD 2160p 59.94**

# 編集素材の最適化

メディアを最適化することで重い素材も軽くなり、編集しやすくなります。

## 最適化メディアとレンダーキャッシュ設定

ファイル > プロジェクト設定...
* マスター設定 > 最適化メディアとレンダーキャッシュ > <br>　最適化メディアの解像度：**オリジナル**<br>　最適化メディアのフォーマット：**ProRes 422 LT**<br>　レンダーキャッシュのフォーマット：**ProRes 422 LT**

![ドリキンの設定](https://mstdn.guru/system/media_attachments/files/000/243/437/original/cddd9ebaf615de32.png)<br>[注釈](https://mstdn.guru/@drikin/100485117361448143)

## 最適化メディアの解像度について<br>（自動選択よりも固定した方が品質は安定する）
* オリジナル：解像度を劣化させない
* 1/2 ハーフ：解像度を半分にする
* 1/4 クアッド：解像度を1/4にする（UHDならFullHD相当、FullHDなら960x540）

解像度を小さくすればするほど編集は軽くなる。オリジナルではその他の解像度よりデータ使用量が増えます。

## 最適化フォーマットについて
* 非圧縮はとても重い、選んではいけない。
* ProRes と DNxHR は上にあるほど高品質で重い。下にあるほど軽い。
* 軽い（標準）フォーマットは ProRes LT もしくは DNxHR LB です。<br>とはいえ、いずれもビットレートはフルHDで100Mbps相当あります。

![最適化メディアのフォーマット](https://mstdn.guru/system/media_attachments/files/000/243/496/original/cf5d3767b56187e4.png)

### Apple ProRes 422 LT
このコーデックは、ストレージ容量およびデータレートが限られている環境に最適です。ターゲットデータレートは、1920 × 1080、29.97 fps のソースで約 102 Mbps です。

参考：[Apple ProRes について - Apple サポート](https://support.apple.com/ja-jp/HT202410)

## 最適化したメディアを生成

1. 映像素材をすべて選び、右クリックします。
2. 最適化したメディアを生成 を選びます。<br>![最適化したメディアを生成](https://mstdn.guru/system/media_attachments/files/000/243/445/original/2d3a6e43813a78e1.png)
3. 処理が完了するまで待ちます。
4. 再生メニューから 最適化したメディアがある場合は使用 にチェック（デフォルトで有効）<br>![最適化したメディアがある場合は使用](https://mstdn.guru/system/media_attachments/files/000/243/446/original/6a92e1377958133a.png)

ストレージの空き容量に不安がある場合には編集後、適宜 Delete Optimized Media... から削除します。最適化メディアの削除はプロジェクト単位です。編集が長期にわたると推定される場合ではプロジェクトを分けましょう。

# 別録り音声との同期（Auto Sync Audio）

音声同期するにはビデオクリップと音声クリップ(.wav)を同時に選択して、右クリックすると Auto Sync Audio のメニューが出てくる。<br>注意：複数クリップはうまくいかないかも。１クリップずつ行う。
* Based on Waveform<br>ビデオクリップの音声を、同期したWaveファイルに置き換える
* Based on Waveform and Append Tracks<br>ビデオクリップに同期したWaveファイルをオーディオトラックに追加する(A2)

この操作はタイムラインにのせる前に、メディアかエディットワークスペースのビン内で行う。

![メディアとエディット](https://mstdn.guru/system/media_attachments/files/000/243/458/original/d8a43729ebf17291.png)

# 音量の自動調整

オーディオの基準としてメーターのレッドが出るか出ないかのところで調整するのが望ましい。タイムラインに波形を表示した時、ピークの波形が白いバーぐらいがちょうどいい。<br>タイムラインの全クリップ選択して Normalize Audio Levels... すると全体でバランスしたままピークを 0 dBFS まで持ち上げられる。<br>重要：後述の音声加工をするなら 0 dBFS のままでOK

![音声自動調整](https://mstdn.guru/system/media_attachments/files/000/243/440/original/3d2a9be86b25bdf6.png)

# VLOG 向け音声加工（トラックごと）

Fairlight ワークスペースを開き、ミキサーを表示させる。

![FairlightFX](https://mstdn.guru/system/media_attachments/files/000/243/468/original/3b6c2c8e302183ba.png)

* エフェクト > FairlightFX > Noise Reduction<br>　左上のプルダウンから Reset Noise Profile を選ぶ。<br>　Auto Speech Mode ：有効<br>　（設定値はデフォルトから変えない）<br>　![Noise Reduction](https://mstdn.guru/system/media_attachments/files/000/243/469/original/7f1af00535f1a14e.png)
* エフェクト > FairlightFX > Vocal Channel<br>　High Pass：有効<br>　Compressor：有効<br>　（設定値はデフォルトから変えない）<br>　![Vocal Channel](https://mstdn.guru/system/media_attachments/files/000/243/470/original/a2286ca26a8f57e1.png)

参考：[動画編集で使える3つの小技 #DavinciResolve #559 #4K #α7III - YouTube](https://www.youtube.com/watch?v=tkJ6dlSVZkE)

