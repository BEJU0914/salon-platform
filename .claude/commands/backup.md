バックアップを作成してください。

## 手順

1. `.backups/` ディレクトリがなければ作成する
2. 現在の日時を `YYYYMMDD_HHMMSS` 形式で取得する
3. `.backups/{日時}/` ディレクトリを作成する
4. プロジェクト内の全HTML/CSS/JSファイルを、ディレクトリ構造を保ったままコピーする
   - 対象: `index.html`, `dashboard/`, `staff/`, `store-management/`, `before-after/`, `guides/`
   - 除外: `.git/`, `.backups/`, `node_modules/`
5. バックアップ完了後、以下を報告：
   - バックアップ先パス
   - バックアップしたファイル数
   - バックアップサイズ
6. 古いバックアップが5個以上ある場合は、最も古いものを削除するか確認する

注意: `.backups/` は `.gitignore` に含まれているため、GitHubにはアップロードされません。ローカルの安全ネットです。
