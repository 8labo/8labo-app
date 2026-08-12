# Supabase Migrations

2026-08-12以降の８LABO共通データベース変更は、このディレクトリに時系列で追加します。

- 適用済みmigrationは原則変更しない
- 変更は新しいmigrationとして追加する
- 個人情報・秘密鍵・管理者固有UUIDは保存しない
- ACADEMY/BizFit等の固有テーブル追加も、共通DBへ影響する変更はここで管理する

初期構造は `../baseline/2026-08-12_initial_schema.sql` を参照してください。
