## `アプリケーションのコンポーネントで、ハンドルされていない例外が発生しました。`という警告ウィンドウが表示される
ウィンドウ下部の`詳細`ボタンをクリックして表示される
```cs
Just-In-Time (JIT) デバッグを呼び出すための詳細については、
ダイアログ ボックスではなく、このメッセージの最後を参照してください。

************** 例外テキスト **************
```
以降のメッセージ内容にて、エラー内容の特定が可能です。

### ケース1
```cs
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
+ 以下のリンクを右クリックして`名前を付けてリンク先を保存`を選択してファイルをダウンロードし、再配置してください。
    + [keymouse.csv](https://raw.githubusercontent.com/96ENU-kuroinu/Vtuber2-md/main/document/csv/keymouse.csv)
    + [shortcuts.csv](https://raw.githubusercontent.com/96ENU-kuroinu/Vtuber2-md/main/document/csv/shortcuts.csv)

### ケース2
```cs
System.NullReferenceException: オブジェクト参照がオブジェクト インスタンスに設定されていません。
場所 InstantVtuber_2.SubForm.FormVtuberMenu.IsMoved()
場所 InstantVtuber_2.SubForm.FormVtuberMenu.GetKey()
場所 InstantVtuber_2.SubForm.FormVtuberMenu.Timer_Tick(Object sender, EventArgs e)
場所 System.Windows.Threading.DispatcherTimer.FireTick(Object unused)
場所 System.Windows.Threading.ExceptionWrapper.InternalRealCall(Delegate callback, Object args, Int32 numArgs)
場所 System.Windows.Threading.ExceptionWrapper.TryCatchWhen(Object source, Delegate callback, Object args, Int32 numArgs, Delegate catchHandler)
場所 System.Windows.Threading.DispatcherOperation.InvokeImpl()
場所 MS.Internal.CulturePreservingExecutionContext.CallbackWrapper(Object obj)
場所 System.Threading.ExecutionContext.RunInternal(ExecutionContext executionContext, ContextCallback callback, Object state, Boolean preserveSyncCtx)
場所 System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state, Boolean preserveSyncCtx)
場所 System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state)
場所 …CulturePreservingExecutionContext.Run(CulturePreservingExecutionContext executionContext, ContextCallback callback, Object state)
場所 System.Windows.Threading.DispatcherOperation.Invoke()
場所 System.Windows.Threading.Dispatcher.ProcessQueue()
場所 System.Windows.Threading.Dispatcher.WndProcHook(IntPtr hwnd, Int32 msg, IntPtr wParam, IntPtr lParam, Boolean& handled)
場所 MS.Win32.HwndWrapper.WndProc(IntPtr hwnd, Int32 msg, IntPtr wParam, IntPtr lParam, Boolean& handled)
場所 MS.Win32.HwndSubclass.DispatcherCallbackOperation(Object o)
場所 System.Windows.Threading.ExceptionWrapper.InternalRealCall(Delegate callback, Object args, Int32 numArgs)
場所 System.Windows.Threading.ExceptionWrapper.TryCatchWhen(Object source, Delegate callback, Object args, Int32 numArgs, Delegate catchHandler)
場所 System.Windows.Threading.Dispatcher.LegacyInvokeImpl(DispatcherPriority priority, TimeSpan timeout, Delegate method, Object args, Int32 numArgs)
場所 MS.Win32.HwndSubclass.SubclassWndProc(IntPtr hwnd, Int32 msg, IntPtr wParam, IntPtr lParam)
場所 System.Windows.Forms.UnsafeNativeMethods.DispatchMessageW(MSG& msg)
場所 …ation.ComponentManager.System.Windows.Forms.UnsafeNativeMethods.IMsoComponentManager.FPushMessageLoop(IntPtr dwComponentID, Int32 reason, Int32 pvLoopData)
場所 System.Windows.Forms.Application.ThreadContext.RunMessageLoopInner(Int32 reason, ApplicationContext context)
場所 System.Windows.Forms.Application.ThreadContext.RunMessageLoop(Int32 reason, ApplicationContext context)
場所 System.Windows.Forms.Form.ShowDialog(IWin32Window owner)
場所 InstantVtuber_2.FormMain.ExecuteFormVtuber()
場所 System.Windows.Forms.Control.OnClick(EventArgs e)
場所 System.Windows.Forms.Button.OnClick(EventArgs e)
場所 System.Windows.Forms.Button.OnMouseUp(MouseEventArgs mevent)
場所 System.Windows.Forms.Control.WmMouseUp(Message& m, MouseButtons button, Int32 clicks)
場所 System.Windows.Forms.Control.WndProc(Message& m)
場所 System.Windows.Forms.ButtonBase.WndProc(Message& m)
場所 System.Windows.Forms.Button.WndProc(Message& m)
場所 System.Windows.Forms.NativeWindow.Callback(IntPtr hWnd, Int32 msg, IntPtr wparam, IntPtr lparam)
```

+ 以下のファイルが破損している可能性があります。
    ```sh
    C:\InstantV_2\Setting\keymouse.csv
    C:\InstantV_2\Setting\shortcuts.csv
    ```
+ 以下のリンクを右クリックして`名前を付けてリンク先を保存`を選択してファイルをダウンロードし、再配置してください。
    + [keymouse.csv](https://raw.githubusercontent.com/96ENU-kuroinu/Vtuber2-md/main/document/csv/keymouse.csv)
    + [shortcuts.csv](https://raw.githubusercontent.com/96ENU-kuroinu/Vtuber2-md/main/document/csv/shortcuts.csv)

## 画像、設定などのオートセーブが実行されない
以下の原因が考えられます。

1. Cドライブへの書き込み権限が存在しないアカウントでWindowsにログインしている
    1.  `Shift`キーを押しながら「だれでもVtuber」のショートカットアイコンを右クリック
    1.  `管理者として実行`を選択
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/autoSave001.png">
        </div>
    + この操作でオートセーブが正しく行われた場合、アカウントの権限不足が原因と考えられます。

1. ウィルス対策ソフトなどにより、「だれでもVtuber」の書き込み操作がブロックされている
    + 有料のウィルス対策ソフトを導入されている方は「だれでもVtuber」がブロック対象になっていないかご確認ください。

## アバターの動きがカクカクしている
以下の原因が考えられます。

1. パフォーマンス設定が「軽量」になっている
    + 「メイン設定画面」の「パフォーマンス設定」で「軽量」を選択している方が該当します。この設定は低いFPSでアバターを表示する為、動きがカクカクして見える場合があります(この設定は初期値が「軽量」となっています)。
        <div style="text-align:center">
            <img src="https://github.com/96ENU-kuroinu/Vtuber2-md/wiki/images/vtuber2/performance001.png">
        </div>

    + 「パフォーマンス設定」で「通常」を選択していただき、アバターの動きが滑らかになるかご確認ください。

1. PCスペック、動作環境に問題がある
    + ゲームやOBSとの同時起動などでPCに負荷がかかると、アバターが滑らかに表示できなくなる場合があります。
## 「だれでもVtuber」でメモリ不足のエラーが発生する
`Ver2.2.0`までの「だれでもVtuber」は、プログラムの仕様により以下のようなファイルを読み込むとメモリ不足のエラーが発生しやすくなっております。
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