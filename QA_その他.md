## `アプリケーションのコンポーネントで、ハンドルされていない例外が発生しました。`という警告ウィンドウが表示される
ウィンドウ下部の`詳細`ボタンをクリックして表示される
```cs
Just-In-Time (JIT) デバッグを呼び出すための詳細については、
ダイアログ ボックスではなく、このメッセージの最後を参照してください。

************** 例外テキスト **************
```
以降のメッセージ内容にて、エラー内容の特定が可能です。

1. メッセージが以下の場合
    ```cs
    Just-In-Time (JIT) デバッグを呼び出すための詳細については、
    ダイアログ ボックスではなく、このメッセージの最後を参照してください。

    ************** 例外テキスト **************
    System.ArgumentOutOfRangeException: インデックスが範囲を超えています。負でない値で、コレクションのサイズよりも小さくなければなりません。
    パラメーター名:index
    場所 System.ThrowHelper.ThrowArgumentOutOfRangeException(ExceptionArgument argument, ExceptionResource resource)
    場所 System.Collections.Generic.List`1.get_Item(Int32 index)
    場所 InstantVtuber_2.FormMain.KeyTextChange()
    場所 InstantVtuber_2.FormMain.FormMain_Load(Object sender, EventArgs e)
    場所 System.Windows.Forms.Form.OnLoad(EventArgs e)
    場所 System.Windows.Forms.Form.OnCreateControl()
    場所 System.Windows.Forms.Control.CreateControl(Boolean fIgnoreVisible)
    場所 System.Windows.Forms.Control.CreateControl()
    場所 System.Windows.Forms.Control.WmShowWindow(Message& m)
    場所 System.Windows.Forms.Control.WndProc(Message& m)
    場所 System.Windows.Forms.Form.WmShowWindow(Message& m)
    場所 System.Windows.Forms.NativeWindow.Callback(IntPtr hWnd, Int32 msg, IntPtr wparam, IntPtr lparam)
    ```

    + 以下のファイルが破損している可能性があります。
        ```sh
        C:\InstantV_2\Setting\keymouse.csv
        C:\InstantV_2\Setting\shortcuts.csv
        ```
    + 以下のリンクで`名前を付けてリンク先を保存`を選択してファイルをダウンロードし、再配置してください。
        + [keymouse.csv](https://raw.githubusercontent.com/96ENU-kuroinu/Vtuber2-md/main/document/csv/keymouse.csv)
        + [shortcuts.csv](https://raw.githubusercontent.com/96ENU-kuroinu/Vtuber2-md/main/document/csv/shortcuts.csv)

## 「だれでもVtuber」の商用利用について
以下の2点をお守りいただいている限り、YouTube、ニコニコ動画、twitchその他動画共有サービス等での商用利用に制限は設けておりません。概要欄等へのクレジット表記も任意です。

1. 著作権を侵害する画像を使用しないこと
1. だれでもVtuberを複製、他人に譲渡しないこと

(Twitterで[「#だれでもVtuber」でツイート](https://twitter.com/intent/tweet?hashtags=%E3%81%A0%E3%82%8C%E3%81%A7%E3%82%82Vtuber)していただくと開発者が喜びます)

## 「だれでもVtuber」に対応したイラスト依頼について
+ BOOTH、Skeb、ココナラ、SKIMA等で「だれでもVtuber」に対応したイラストの依頼を受け付けることに関して、特に制限は設けておりません。
    + 依頼の受付に関するご報告も不要とさせていただいております。
    + 当サークルも[Skeb](https://skeb.jp/@96ENU)にてイラストの依頼を募集しております。「だれでもVtuber」用に限らず、お気軽にご依頼ください。
+ ​依頼を受け付けるにあたって、イラストデータのレイアウト等でご不明な点がございましたら[問い合わせ](問い合わせ)のいずれかでご質問ください。

## Ver1とVer2の違いが知りたい

| 機能                             | [Ver1(有料版)](https://96enu.booth.pm/items/2442326)               | [Ver2](https://96enu.booth.pm/items/2495966)| 
| -------------------------------- | -------------------------- | ------------------------------------------- | 
| 対応拡張子                       | <li>PNG(透過) <li>PNG(非透過)           | <li>JPEG <li>JPG <li>PNG(透過) <li>PNG(非透過) <li>GIF(透過) <li>GIF(非透過) <li>MP4  | 
| GIFアニメ再生                    | :x:                        | :o:                                         | 
| 画面テーマ切替                   | <li>ライトテーマのみ           | <li>ライトテーマ <li>ダークテーマ                   | 
| 起動時のバージョンチェック       | :x:                        | :o:                                         | 
| アップデート時のセーブデータ引継 | :x:                        | :o:                                         | 
| まばたきのオン/オフ              | :x:                        | :o:                                         | 
| 音声入力中の動作切替             | <li>口を開けたまま | <li>口を開けたまま <li>口を開閉する                 | 
| 「常に手前に表示」のオン/オフ    | :x:                        | :o:                                         | 
| Escキーでモーションを一時停止    | :x:                        | :o:                                         | 
| 登録可能表情数                   | 4(`Ctrl`+矢印キー)           | 14(`Ctrl`+矢印キー、`Ctrl`+数字キー)            | 

## 商品名の【64bit】ってなに？
+ ご使用のPCが「だれでもVtuber」に対応しているための条件となります。
+ Windows10の場合、以下の手順で確認できます。
    1. `Win`キーを押してスタートメニューを表示し、歯車マークのボタンをクリックして`設定`ウィンドウを開く
    1. `設定`ウィンドウの`システム`をクリックする
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/64bit001.png">
        </div>
    1. `システム`の左下にある`詳細情報`または`バージョン情報`をクリックする
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/64bit002.png">
        </div>
    1. `詳細情報`の`システムの情報`に、`64ビット オペレーティングシステム`と記載があれば、「だれでもVtuber」に対応していることになります。記載がない場合、非対応となります。
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/64bit003.png">
        </div>
    1. Windows10は32bitから64bitへの変更が可能なようです。[こちら](https://oxynotes.com/?p=11940)の記事を参考にしてください。

## Ver2の利用にはVer1購入済みでも再度購入が必要なのか
​大変申し訳ございませんが、再度[こちら](https://96enu.booth.pm/items/2495966)からご購入していただく必要があります。

## 「だれでもVtuber」でメモリ不足のエラーが発生する

`Ver2.2.0`までの「だれでもVtuber」は、プログラムの仕様により以下のようなファイル読み込みを行うとメモリ不足のエラーが発生しやすくなっております。
+ 非常にコマ数の多い`GIF`ファイル
+ 非常に解像度の高い`JPEG`,`PNG`ファイル

この不具合は`Ver2.2.1`のアップデートで改善しています。

また、負荷の高い3Dゲームなどと同時に起動すると、読み込んだファイルに関係なくエラーが発生する可能性があります。

エラーが発生した場合は、
```sh
C:\InstantV_2\saveImage
```
内の画像をすべて削除してから、「だれでもVtuber」を起動してください。

削除後も同様の不具合が発生する場合は、[問い合わせ先](問い合わせ)のいずれかにその旨お伝えください。

---
+ [だれでもVtuber QA 目次ページに戻る](Q&A_Ver2)
+ [だれでもVtuber 目次ページに戻る](だれでもVtuber)
+ [トップページに戻る](Home)