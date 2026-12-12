# palate-web

パレット単独アプリの公開先（GitHub Pages）。

| パス | 中身 |
|---|---|
| `bundle/version.json` + `bundle/palate-bundle-<版数>.zip` | 画面バンドル（OTA）のマニフェストと実物 |
| `apk/version.json` + `apk/palate.apk` | APK 自己更新のマニフェストと実物 |

配置は `4423ai/palate` リポジトリの `publish` ブランチから
取り出して行う（手順は palate リポジトリの README 参照）。
