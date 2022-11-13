## OBSでキャプチャすると画面が真っ暗になる
1. `ソース`から`ウィンドウキャプチャ`を選択します。
    <div style="text-align:center">
        <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/OBS002.png">
    </div>
1. `ウィンドウ`で`モーション実行画面`を選択し、`キャプチャ方法`で`Windows Graphic Capture`を選択してください。
    <div style="text-align:center">
        <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/OBS003.png">
    </div>

## OBSで`Windows Graphic Capture`が選択できない・選択肢が表示されない
1. ご使用のPCが[動作環境:computer:](動作環境)の条件を満たしているか確認してください。
1. [OBS 公式サイト](https://obsproject.com/ja/download)で、PCにインストールされているOBSが最新バージョンか確認してください。
1. 1、2どちらも問題ない場合、OBSの初期化が必要な可能性があります。
    + OBS設定バックアップ・初期化の手順
        1. [こちら](https://vip-jikkyo.net/reset-obs-to-default-settings)の記事を参考に、設定のバックアップに必要なファイルのコピーを作成します。
        1. OBSをアンインストールします。
        1. [OBS 公式サイト](https://obsproject.com/ja/download)から最新バージョンをダウンロードし、インストールします。
        1. [OBSでキャプチャすると画面が真っ暗になる](QA_OBS#obsでキャプチャすると画面が真っ暗になる)の手順に従って操作を進め、`Windows Graphic Capture`が選択できる・選択肢が表示されるようになっていることを確認してください。
    + 上記手順で解決しない場合は、[問い合わせ先](問い合わせ)のいずれかにその旨お伝えください。

## 透過PNG、透過GIFをOBSでキャプチャすると透過部分が黒くなる
OBSは背景が透過されたウィンドウを正しくキャプチャできないようです。「だれでもVtuber」をOBSと連携させたい場合は、画像背景を単色で塗りつぶしてください。
+ <ruby>GB<rp>（</rp><rt>グリーンバック</rt><rp>）</rp></ruby>や<ruby>BB<rp>（</rp><rt>ブルーバック</rt><rp>）</rp></ruby>をOBS上で透過する手順
    1. `ソース`一覧のキャプチャ項目を右クリックして`フィルタ`を選択します。
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/OBS004.png">
        </div>
    1. 表示されたフィルタウィンドウの`エフェクトフィルタ`に`カラーキー`または`クロマキー`を追加してください。
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/OBS005.png">
        </div>
    1. `カラーキー`を使用する場合は、`色キーの種類`で`カスタム色`を選択し、`キーの色`に背景色と同じ色をHTMLカラーコードで指定してください。
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/OBS006.png">
        </div>
    1. `滑らかさ`のトラックバーを調節することで、ジャギーの発生を抑えることができます。
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/OBS007.png">
        </div>

## <ruby>GB<rp>（</rp><rt>グリーンバック</rt><rp>）</rp></ruby>画像、<ruby>BB<rp>（</rp><rt>ブルーバック</rt><rp>）</rp></ruby>画像をOBSでキャプチャするとフチに黒い背景が表示される
+ OBSでは、キャプチャ対象のウィンドウの一部分をトリミングして表示することが可能です。
+ `alt`キーを押しながらキャプチャ対象の素材の枠をドラッグすることで、キャプチャ範囲を調節できます。
+ このトリミングにより、キャプチャ中に黒い背景が映り込まないようにしていただくことが可能です。
    + 「[OBS キャプチャ トリミング](https://www.google.com/search?q=OBS+%E3%82%AD%E3%83%A3%E3%83%97%E3%83%81%E3%83%A3+%E3%83%88%E3%83%AA%E3%83%9F%E3%83%B3%E3%82%B0&rlz=1C1TKQJ_jaJP1017JP1017&oq=OBS+%E3%82%AD%E3%83%A3%E3%83%97%E3%83%81%E3%83%A3+%E3%83%88%E3%83%AA%E3%83%9F%E3%83%B3%E3%82%B0&aqs=chrome..69i57.540j0j7&sourceid=chrome&ie=UTF-8)」などで検索していただくと詳しい説明記事がヒットすると思います。

## OBSに複数の「だれでもVtuber」ウィンドウをキャプチャさせたい
+ OBSの`ウィンドウキャプチャ`は、同じ名前のウィンドウを同時に複数キャプチャすることができないようです。
    + キャプチャ対象を「ウィンドウの名前」で選択するため、同じ名前のウィンドウがあるとOBSにはどのウィンドウが選ばたのか分からなくなってしまいます。
+ `ver2.0.3`以降は「だれでもVtuber」を同時起動するとウィンドウ名が以下のように起動順に採番され、重複しないようにしてこの問題を解決しています。
    + モーション実行画面(1)
    + モーション実行画面(2)
    + …
+ ​アップデートがお済みでない方は[こちら](https://96enu.booth.pm/items/2495966)から最新版のダウンロード・更新をよろしくお願い致します。

---
+ [だれでもVtuber QA 目次ページに戻る](Q&A_Ver2)
+ [だれでもVtuber 目次ページに戻る](だれでもVtuber)
+ [トップページに戻る](Home)