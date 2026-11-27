# mellow day｜24時間プランナー

GitHub Pagesで公開するためのファイル一式です。無料で公開でき、独自ドメインは不要です。

## 公開手順（iPhoneでもPCでも可）
1. GitHubにサインインし、右上の **＋ → New repository** を選びます。
2. Repository name を `mellow-day-planner` にし、 **Public** を選んで作成します。
3. **Add file → Upload files** から、このフォルダ内のファイル5点（`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`）をアップロードして **Commit changes**。
4. リポジトリの **Settings → Pages** を開きます。
5. **Build and deployment** の Source を **Deploy from a branch**、Branch を **main**、Folder を **/(root)** にして **Save**。
6. 1〜数分待つと `https://あなたのGitHubユーザー名.github.io/mellow-day-planner/` で公開されます。

## iPhoneでホーム画面に追加
1. 公開URLをSafariで開く。
2. 共有ボタン → **ホーム画面に追加**。
3. 追加したアイコンから起動できます。

## 保存について
予定・カテゴリー・履歴・曜日テンプレートはブラウザの端末内ストレージ（localStorage）に保存します。サーバーや他の端末とは同期しません。SafariのWebサイトデータを消去するとデータも消えるため、必要なら定期的に記録を控えてください。
