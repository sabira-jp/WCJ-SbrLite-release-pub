# SbrLite Manager

[最新版をダウンロード](https://github.com/sabira-jp/WCJ-SbrLite-release-pub/releases/latest)

| 対象 | 初回インストール用ファイル |
|---|---|
| Windows x64 | `SbrLite-Manager-Windows-x64-setup.exe` |
| macOS Apple Silicon | `SbrLite-Manager-macOS-arm64.app.tar.gz` |

Macでは展開したアプリを更新可能なアプリケーションフォルダへ移動してから起動してください。管理画面の利用には別途、接続先の設定が必要です。

v0.2.0以降の管理アプリは起動時に新版を照会し、更新用署名とバージョンを検証してから更新します。`latest.json` と `.sig` は更新処理に使用します。

更新用署名とOSの発行元認証は別の仕組みです。初回配布版はWindowsの発行元署名・Appleの公証を取得していません。
