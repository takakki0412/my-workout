MY WORKOUT PWA

GitHub Pagesへの公開:
1. GitHubで新規Public repositoryを作成（例: my-workout）
2. このZIPを展開し、中身のファイル・フォルダをリポジトリ直下へアップロード
   index.html / manifest.webmanifest / sw.js / icons/ / .nojekyll
3. Commit changes
4. Repository > Settings > Pages > Build and deployment
   Source: Deploy from a branch
   Branch: main / (root) > Save
5. 数分後 https://<GitHubユーザー名>.github.io/my-workout/ をSafariで開く
6. Safariの共有 > ホーム画面に追加

注意:
- GitHub Pagesのサイトは公開URLになります。記録データはGitHubへ送られず、iPhoneのIndexedDBに保存されます。
- Safariとホーム画面版は同じオリジンの保存領域を利用します。ホーム画面追加後は必ずテスト記録とバックアップを確認してください。
- iPhoneのSafariで開いてホーム画面に追加してください。
- データ消去・ブラウザデータ削除・アプリ削除などに備え、設定から定期的にJSONバックアップを保存してください。
- 消費カロリーはMETsに基づく概算で、実測値ではありません。ウォーキング速度や傾斜等により実際と差があります。
