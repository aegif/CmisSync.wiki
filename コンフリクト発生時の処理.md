シナリオ:
Scenario:

1. ユーザーAとユーザーBが共に`logo.jpg`を同期します
1. Both UserA and UserB synchronize the file `logo.jpg`.
2. ユーザーAとユーザーBが共にオフラインとなり, オフラインの間に`logo.jpg`を編集します
2. Both UserA and UserB go offline, and edit `logo.jpg` while offline.
3. ユーザーAがオンラインになると、CmisSyncはユーザーAの編集した`logo.jpg`をサーバーへアップロードします
3. UserA goes back online. CmisSync uploads UserA's version of `logo.jpg` to the server.
4. 続いてユーザーBがオンラインになると、CmisSyncはユーザーBの編集した`logo.jpg`をサーバーへアップロードしようとします。しかし、そのファイルはユーザーAによってアップデートが行われています
4. UserB goes back online. CmisSync tries to uploads UserA's version of `logo.jpg` to the server, but realizes that the file has been updated by UserA already.
5. ユーザーBのPCでは、CmisSyncはユーザーBの編集した`logo.jpg`を`logo.jpg_UserB-version`にリネームします、そしてユーザーA
の編集した`logo.jpg`をダウンロードします。
5. On UserB's computer, CmisSync renames UserB's `logo.jpg` to `logo.jpg_UserB-version` and downloads UserA's `logo.jpg`.
6. ユーザーBのPCには2つのバージョンのファイルが存在します、そのため、次のいずれかを行う必要があります:
 a: ユーザーAが編集したバージョンを残す: `logo.jpg_UserB-version`を削除し、ユーザーAの編集した`logo.jpg`を残す
 b: ユーザーBが編集したバージョンを残す: ユーザーAの編集した`logo.jpg`を削除し、`logo.jpg_UserB-version`を`logo.jpg`にリネームする
 c: 両方の内容をマージして`logo.jpg`として保存し、`logo.jpg_UserB-version`を削除する`

CmisSyncはファイルを新しく作った際のコンフリクトを同じような方法で処理します
CmisSync handles file creation conflicts in a similar way.

コンフリクトの解消は出来る限り早く行うことをおすすめします。もしマージが終了する前に別のコンフリクトが発生すると、それは同じように処理されて、ファイル名に付くサフィックスが`_UserB-version (1)`のようになります。
It is a good idea to solve conflicts as soon as possible. If another conflict happens before the merge is complete, it is handled the same way, with a suffix like `_UserB-version (1)`.

<h3>Tip</h3>
* 多くの企業においてコンフリクトは頻繁には発生しません。同期間隔を低くすることによって、コンフリクトの確率をかなり下げることが可能です。Aegifではあなたの会社にあわせた即利用可能な設定を施した、カスタマイズしたCmisSyncのインストーラーを提供可能です。
* In most companies, conflicts do not happen often. The probability of conflicts can be decreased considerably by setting up a low sync interval. Aegif can provide you a customized CmisSync installer with out-of-the-box settings adapted to your company.