# おやすみ音 v1.0.0（GitHub Pages公開手順・WindowsだけでOK）

## 入っているファイル
- `index.html`：アプリ本体（ダークUI・4プリセット・15/30/60分タイマー・前回設定記憶・Media Session対応）
- `manifest.json`：iPhone「ホーム画面に追加」用設定
- `sw.js`：Service Worker（キャッシュ名 `sleep-pwa-v1.0.0`）
- `icon.svg`：アプリアイコン

## GitHub Pagesで公開する手順（Mac不要）
1. GitHubにログインして新しいリポジトリを作る（例：`sleep-pwa`、Public）
2. `Add file` → `Upload files` でこのフォルダの中身を全部アップロードして Commit
3. リポジトリの `Settings` → `Pages` を開く
4. `Source` を `Deploy from a branch`、`Branch` を `main` / `/ (root)` にして Save
5. 数分後に表示される `https://<ユーザー名>.github.io/sleep-pwa/` をiPhoneのSafariで開く
6. 共有ボタン →「ホーム画面に追加」で完了

## 更新するときのルール
- ファイルを差し替えるときは、`sw.js` の `CACHE_NAME`（例：`sleep-pwa-v1.0.1`）と画面下の版番号を一緒に上げる。

## 注意
- 起床アラームはiPhone標準「時計」アプリを併用してください。
- ロック中にタイマーで確実に止めたい場合は、15/30/60分の尺・フェードアウトを焼き込んだ固定MP3を `<audio>` で流し切る方式へ切り替えます（実機チェック後に反映）。
