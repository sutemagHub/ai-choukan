# 生成AI朝刊

毎朝7時に、その日の生成AIニュースを届けるAndroidアプリです。

- `android/` … アプリのコード（GitHub Actionsで自動ビルド）
- `data/` … ニュースのデータ。毎朝Claudeの定期タスクが更新します
  - `data/latest.json` … 最新の号
  - `data/editions/YYYY-MM-DD.json` … 各日の号
  - `data/index.json` … 号の一覧（新しい順）
- `data/musk/` … マスク・スペースXのニュース（毎日11:30）
- `data/sns/` … 世界のSNSで話題のトピック10選（毎日11:30）。各トピックに `rank`・`countries`・`services` が付きます

アプリとページでは、号全体や1本ずつを音声で読み上げられます（アプリはスマホの読み上げエンジン、ブラウザはWeb Speechを使用）。

## インストール

スマホで [最新リリース](https://github.com/sutemagHub/ai-choukan/releases/latest) を開き、`ai-choukan.apk` をダウンロードしてインストールします。
