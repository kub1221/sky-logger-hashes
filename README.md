# sky archive ｜ 撮影記録

[English](#english)

空を見上げた場所で、地上にもカメラを向けます。

sky archive では、空と、その下に広がる風景を一組の映像として残しています。空だけを収めた映像もあります。

## 映像の撮影記録を確かめる

**アプリで鑑賞中の方**は、映像の再生画面で **「…」→ ABOUT → この映像の撮影記録** を選んでください。撮影IDの入力は不要です。空と地上が一組の映像では、それぞれの結果が表示されます。

**撮影IDをお持ちの方**は、[照合ページ](https://kub1221.github.io/sky-logger-hashes/verify.html) にIDを入力し、「照合する」を選んでください。

## 「一致」とは

同じ撮影IDについて、GitHubとFirestoreの2か所に公開されたハッシュ値が同じことを示します。ハッシュ値は、撮影時に記録した時刻や位置情報などから作る64文字の英数字です。

映像そのものは計算に使いません。この照合では、映像の変更の有無や、記録された時刻・位置の精度は確認できません。

## 撮影と原本の保管

撮影用アプリ「Sky Logger」で記録する際は、最初にスマートフォンのQRコードをカメラに映します。そのまま録画を続けて、目の前の風景を撮影します。

撮影原本（Blackmagic RAW／BRAW）は制作側で保管しています。記録システムの導入前に撮影した初期の映像「Genesis」には、照合できる公開記録がありません。

[撮影と記録について](https://kub1221.github.io/sky-app-support/provenance.html)

<details>
<summary>公開データを自分で見比べる方法</summary>

1. [撮影IDの一覧](https://github.com/kub1221/sky-logger-hashes/tree/main/hashes) では、ファイル名から末尾の `.txt` を除いた部分が撮影IDです。ファイル内の1行がGitHubに公開されたハッシュ値（SHA-256）です。
2. [照合ページ](https://kub1221.github.io/sky-logger-hashes/verify.html) に同じIDを入力して照合し、「Firestore の記録を開く」から公開記録の `fields.hash.stringValue` を確認します。アプリから開いた場合は「撮影IDとハッシュ値」を展開すると、両方の記録を開けます。
3. 2つの値を比較します。「不一致」は値が異なることを示します。どちらかの値を取得できない場合は、照合結果を判定できません。

アプリからの照合とID入力では、2か所の公開記録を比較します。撮影時のQRコードから撮影IDとハッシュ値を含むURLを開くと、URL内の値も比較します。ページ上ではURLの入手元は判別できません。

映像ごとの照合には `hashes/` 内のファイルを使います。一覧用の `ledger.json` は使いません。GitHubの変更履歴に表示される日時は、GitHubに変更を記録した日時です。

</details>

## English

**Watching a film in sky archive?** Open **… → ABOUT → Records for this film**. No typing is needed. When a film pairs the sky with the landscape below, each recording has its own result.

**Have a recording ID?** Enter it on the [comparison page](https://kub1221.github.io/sky-logger-hashes/verify.html#en) and select **Compare**.

### What a match means

GitHub and Firestore show the same hash for the same recording ID. Sky Logger generates this 64-character value from recording details such as the device time and location. The calculation excludes the footage itself. The comparison cannot detect edits to the film or establish the accuracy of the recorded time or location.

### Filming and storage

When we use Sky Logger, we film the QR code on a phone, then move the phone out of frame and continue filming the scene in the same take. We keep the original Blackmagic RAW (BRAW) files. Early films in the Genesis series predate this system and have no public records to compare.

[Recording and provenance](https://kub1221.github.io/sky-app-support/provenance.html#en)

<details>
<summary>How to compare the public records yourself</summary>

1. In the [list of recording IDs](https://github.com/kub1221/sky-logger-hashes/tree/main/hashes), each filename without `.txt` is an ID. The file contains the SHA-256 hash published on GitHub.
2. Enter the ID on the [comparison page](https://kub1221.github.io/sky-logger-hashes/verify.html#en), select **Compare**, then open the Firestore record and find `fields.hash.stringValue`. From the app, expand **Recording ID and hashes** for links to both records.
3. Compare the two values. A mismatch means the values differ. If either value is unavailable, the comparison is inconclusive.

The app and manual ID lookup compare two public entries. A link containing a recording ID and hash from a QR code also compares the hash in the URL. The page cannot establish where the link came from.

Individual lookups use the file in `hashes/`. They do not depend on `ledger.json`. GitHub history shows when changes were committed.

</details>
