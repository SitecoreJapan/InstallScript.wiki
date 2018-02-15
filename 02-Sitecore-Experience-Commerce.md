# Sitecore Experience Commerce インストール手順
検証済みのバージョンは Sitecore Experience Commerce 9.0 Initial Release になります。

## 環境を整える
今回は、すでにインストール済みの Sitecore Experience Platform に対してインストールをします。
* Sitecore Experience Platform 9.0.1 （[インストール手順](https://github.com/SitecoreJapan/InstallScript/wiki/01-Sitecore-Experience-Platform) )

以下のモジュールを追加インストールします。
* [.NET Core 2.1.4 SDK (Installer for Windows x64)](https://www.microsoft.com/net/download/thank-you/dotnet-sdk-2.1.4-windows-x64-installer)
* [ .NET Core Windows Server Hosting 2.0.0](https://aka.ms/dotnetcore-2-windowshosting)

またインストールに必要な Braintree のアカウントを用意します
* Braintree の Sandbox アカウント（[Braintree](https://www.braintreepayments.com/sandbox) のサイトから無料で取得できます）

## ファイルのダウンロード

今回、インストールをするセットは `c:\deploy` のフォルダを作成して展開していきます。まず、Sitecore Experience Commerce 9.0 Initial Release のページから、Packages for On Premises 2018.01-2.0.254 のファイルをダウンロードして、c:\deploy フォルダに展開します。

```
ファイルの一覧
```
以下のファイルを `c:\deploy\assets` フォルダにダウンロードします。
* [Sitecore Powershell Extensions 4.7.2](https://marketplace.sitecore.net/en/Modules/Sitecore_PowerShell_console.aspx)
* [Sitecore Experience Accelerator 1.6](https://dev.sitecore.net/Downloads/Sitecore_Experience_Accelerator/16/Sitecore_Experience_Accelerator_16_Initial_Release.aspx)

また `Microsoft.Web.XmlTransform.dll` も同様に`c:\deploy\assets`にコピーをします。手順としては、まずは以下の URL からモジュールをダウンロードします。

* Nuget Gallary - [MSBuild.Microsoft.VisualStudio.Web.targets 14.0.0.3](https://www.nuget.org/packages/MSBuild.Microsoft.VisualStudio.Web.targets/) 

Manual download からファイルをダウンロードしたファイル msbuild.microsoft.visualstudio.web.targets.14.0.0.3.nupkg の拡張子 nupkg を zip に変更することで、解凍が可能となります。解凍たフォルダの `tools\VSToolsPath\Web` の中に、 `Microsoft.Web.XmlTransform.dll` があります。この際、ファイルのプロパティを開き、ブロックされている場合は解除する形で準備は完了しました。

* インストール前の確認事項
* インストール前の確認事項
* イベント終了後の事項

