おこづかい管理 Androidプロジェクト

■ GitHubでAPKを作る（PC推奨）
1. GitHubで新しいリポジトリを作成します（Private可）。
2. このフォルダの「中身」をアップロードします。
   .github フォルダが抜けた場合は「Add file > Create new file」で
   .github/workflows/build.yml を作り、内容を貼り付けます。
3. Actionsタブ > Build APK の完了を待ちます（始まらなければ Run workflow）。
4. 実行結果の Artifacts から okozukai-apk をダウンロードし、解凍します。
5. app-debug.apk をスマートフォンに移して開き、インストールを許可します。

■ 注意
- デバッグ版APKです（自分の端末用。ストア公開には使えません）。
- GitHubで作り直すと署名が変わり、上書き更新できないことがあります。
  アンインストールするとデータが消えるので、先に「データを書き出す」をしてください。
