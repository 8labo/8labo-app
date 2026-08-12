# ８LABO Supabase運用ルール

このディレクトリは、８LABO共通WEBアプリのSupabaseデータベース設計・変更履歴をGitHubで管理するためのものです。

## 現在の位置付け

- Supabaseプロジェクト: `8labo-platform`
- 共通DBの正本: Supabase PostgreSQL
- DB設計・変更履歴の正本: このGitHubリポジトリ
- `baseline/2026-08-12_initial_schema.sql` は、2026-08-12にSupabase DashboardのSQL Editorで手動作成した初期構造のスナップショットです。
- 現在のSupabaseプロジェクトにはbaselineの内容がすでに適用済みです。現在の本番DBへbaselineを再実行しないでください。

## ８LABO ID

- 人物ごとに一意の整数連番 `1, 2, 3 ...`
- `0001` 等のゼロ埋めはWEB画面上の表示形式のみ
- DB・CSV・Excelでは整数のまま保持
- 内部の主キーはUUID
- 一度発行した番号は原則再利用しない

## 共通基盤に置くデータ

- 人物
- ログインアカウントとの紐付け
- 家族・保護者関係
- サービス利用状況
- 共通測定データ
- 同意履歴
- スタッフ・権限

ACADEMY、BizFit、EVENT等の個別サービスは、専用UI・業務機能を持ちながら、この共通基盤のデータを直接参照・更新します。

原則は以下です。

> データの正本は共通基盤、利用画面は各サービスに最適化する。

## 今後のDB変更

新しいテーブル、カラム、RLS、関数等を追加・変更する場合は、原則としてSupabase Dashboardへ直接変更するのではなく、`supabase/migrations/` に新しいSQLファイルを追加して履歴を残します。

ファイル名例:

```text
supabase/migrations/20260813090000_add_academy_profiles.sql
supabase/migrations/20260815120000_add_assessment_import.sql
```

一度適用済みのmigrationファイルを書き換えるのではなく、新しいmigrationで変更します。

## 秘密情報

以下はGitHubへコミットしません。

- Database password
- service_role key / secret key
- 個人のAuth UUIDを含む管理者初期登録SQL
- 実際の会員個人情報
- `.env` / `.env.local`

ブラウザ側で使用可能な公開用キーを利用する場合も、環境変数として扱い、秘密鍵と明確に区別します。

## 初期データ移行

既存名簿は、８LABO初期インポート用テンプレートから整理して取り込みます。システム稼働後はDBを正本とし、管理画面から最新版のExcel/CSVをエクスポートできる設計とします。
