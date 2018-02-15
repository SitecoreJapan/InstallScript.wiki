# インストール手順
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

今回、インストールをするセットは `c:\deploy` のフォルダを作成して展開していきます。まず、Sitecore Experience Commerce 9.0 Initial Release のページから、Packages for On Premises 2018.01-2.0.254 のファイルをダウンロードしてして、c:\deploy フォルダに展開します。

```
PS C:\deploy> dir

    Directory: C:\deploy

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
------         4/5/2016   2:49 PM      243137746 Adventure Works Images.zip
------        1/28/2018   9:09 AM         127472 SIF.Sitecore.Commerce.1.0.1748.zip
------        1/26/2018   6:36 AM        1783873 Sitecore Commerce Connect Core 11.0.192.zip
------        1/28/2018   2:39 PM        3450931 Sitecore Commerce Experience Accelerator 1.0.2184.zip
------        1/28/2018   2:39 PM           9708 Sitecore Commerce Experience Accelerator Habitat Catalog 1.0.2184.zip
------        1/28/2018   2:39 PM        5743745 Sitecore Commerce Experience Accelerator Storefront 1.0.2184.zip
------        1/28/2018   2:39 PM        2336169 Sitecore Commerce Experience Accelerator Storefront Themes 1.0.2184.zip
------        1/29/2018   3:05 AM        1819273 Sitecore.BizFX.1.0.572.zip
------        1/26/2018   2:26 PM         833302 Sitecore.BizFX.SDK.1.0.572.zip
------        1/27/2018   8:40 PM       21762447 Sitecore.Commerce.Engine.2.0.1922.zip
------        1/29/2018   2:08 AM        3198581 Sitecore.Commerce.Engine.Connect.2.0.835.update
------        1/29/2018   3:06 AM       23725378 Sitecore.Commerce.Engine.SDK.2.0.1922.zip
------         1/3/2017   7:44 AM      281987890 Sitecore.Commerce.Habitat.Images-1.0.0.zip
------        1/20/2018  11:57 AM       10879879 Sitecore.IdentityServer.1.0.65.zip
------        1/20/2018  11:57 AM          64148 Sitecore.IdentityServer.SDK.1.0.65.zip
------        1/29/2018   3:05 AM          69124 speak-ng-bcl-0.8.0.tgz
------        1/29/2018   3:05 AM         147896 speak-styling-0.9.0-r00078.tgz
```

以下のファイルを `c:\deploy\assets` フォルダにダウンロードします。
* [Sitecore Powershell Extensions 4.7.2](https://marketplace.sitecore.net/en/Modules/Sitecore_PowerShell_console.aspx)
* [Sitecore Experience Accelerator 1.6](https://dev.sitecore.net/Downloads/Sitecore_Experience_Accelerator/16/Sitecore_Experience_Accelerator_16_Initial_Release.aspx)

また `Microsoft.Web.XmlTransform.dll` も同様に`c:\deploy\assets`にコピーをします。手順としては、まずは以下の URL からモジュールをダウンロードします。

* Nuget Gallary - [MSBuild.Microsoft.VisualStudio.Web.targets 14.0.0.3](https://www.nuget.org/packages/MSBuild.Microsoft.VisualStudio.Web.targets/) 

上記のページの Manual download からファイルをダウンロードしたファイル msbuild.microsoft.visualstudio.web.targets.14.0.0.3.nupkg の拡張子 nupkg を zip に変更することで、解凍が可能となります。解凍したフォルダの `tools\VSToolsPath\Web` の中に、 `Microsoft.Web.XmlTransform.dll` のファイルが見つかります。このファイルも、`c:\deploy\assets` のフォルダにコピーをします。

なお、このファイルのプロパティを開いて、ブロックされている場合は解除する形でファイルを使うことができるようになります。。

## 証明書の作成

Sitecore Commerce Engine Connect を設定するための証明書を作成します。

```
New-SelfSignedCertificate -certstorelocation cert:\localmachine\my -dnsname “sxc9.engineconnect”
```

上記のコマンドを実行すると表示される Thumbprint を利用して、以下のファイルを作成します。

```
Export-Certificate -Cert cert:\localMachine\my\ {Thumbprint} -FilePath ‘C:\deploy\assets\EngineConnect.crt’
```

## ファイルの展開

すでに展開している `c:\deploy` の中にある以下のファイルを解凍します。解凍することで、3 つのフォルダが  `c:\deploy` に作成されます。

* SIF.Sitecore.Commerce.1.0.1748.zip
* Sitecore.Commerce.Engine.SDK.2.0.1922.zip
* Sitecore.BizFX.1.0.572.zip


