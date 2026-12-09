# freee MCP アシスタント（Excel アドイン）公式リリース配布リポジトリ

本リポジトリは、Windows デスクトップ版 Excel 向け閲覧専用アドイン **「freee MCP アシスタント」** の公式インストーラーおよび自動アップデート用チェックサム（SHA-256）を配布するための公開リポジトリです。

## ダウンロード

最新版の Windows インストーラー（.exe）および SHA-256 チェックサム（.sha256）は、[Releases](https://github.com/nagaokasangyou/freee-excel-addin-updates/releases/latest) ページからダウンロードできます。

## 自動アップデートについて

- アドイン導入後は、本リポジトリの GitHub Releases（タグ接頭辞 excel-addin-v）を参照して新バージョンを自動検知します。
- ダウンロード時に同梱の .sha256 ファイルとハッシュ値を厳格照合したうえで、安全に上書き更新を行います。
- ソースコードは本リポジトリには含まれません。