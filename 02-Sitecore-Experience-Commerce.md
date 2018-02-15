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

Sitecore Experience Platform 9.0.1 の環境似関しては、インストール開始前に「コントロールパネル」 > 「インデックスマネージャー」を利用して、すべてのインデックスを再構築（ rebuild ）してください。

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
New-SelfSignedCertificate -certstorelocation cert:\localmachine\my -dnsname “xp0.engineconnect”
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

展開をしたあとは、上記の３つの zip ファイルは不要になるため、削除します。
c:\deploy\Sitecore.Commerce.Engine.SDK.2.0.1922 のフォルダにある、`Sitecore.Commerce.Engine.DB.dacpac` ファイルを `C:\deploy\assets` にコピーをします。

完了した段階で、以下のようなフォルダの構成となります。

```
PS C:\deploy> dir

    Directory: C:\deploy

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        2/15/2018   2:22 PM                assets
d-----        2/15/2018   2:12 PM                SIF.Sitecore.Commerce.1.0.1748
d-----        2/15/2018   2:13 PM                Sitecore.BizFX.1.0.572
d-----        2/15/2018   2:13 PM                Sitecore.Commerce.Engine.SDK.2.0.1922
------         4/5/2016   2:49 PM      243137746 Adventure Works Images.zip
------        1/26/2018   6:36 AM        1783873 Sitecore Commerce Connect Core 11.0.192.zip
------        1/28/2018   2:39 PM        3450931 Sitecore Commerce Experience Accelerator 1.0.2184.zip
------        1/28/2018   2:39 PM           9708 Sitecore Commerce Experience Accelerator Habitat Catalog 1.0.2184.zip
------        1/28/2018   2:39 PM        5743745 Sitecore Commerce Experience Accelerator Storefront 1.0.2184.zip
------        1/28/2018   2:39 PM        2336169 Sitecore Commerce Experience Accelerator Storefront Themes 1.0.2184.zip
-a----        1/26/2018   2:26 PM         833302 Sitecore.BizFX.SDK.1.0.572.zip
------        1/27/2018   8:40 PM       21762447 Sitecore.Commerce.Engine.2.0.1922.zip
------        1/29/2018   2:08 AM        3198581 Sitecore.Commerce.Engine.Connect.2.0.835.update
------         1/3/2017   7:44 AM      281987890 Sitecore.Commerce.Habitat.Images-1.0.0.zip
------        1/20/2018  11:57 AM       10879879 Sitecore.IdentityServer.1.0.65.zip
------        1/20/2018  11:57 AM          64148 Sitecore.IdentityServer.SDK.1.0.65.zip
------        1/29/2018   3:05 AM          69124 speak-ng-bcl-0.8.0.tgz
------        1/29/2018   3:05 AM         147896 speak-styling-0.9.0-r00078.tgz
```

`C:\deploy\assets` のフォルダは以下のような構成になります。

```
PS C:\deploy\assets> dir

    Directory: C:\deploy\assets

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----        2/15/2018   2:17 PM            823 EngineConnect.crt
-a----        2/15/2018   2:10 PM          76992 Microsoft.Web.XmlTransform.dll
-a----         1/9/2018   1:53 PM       27264480 Sitecore Experience Accelerator 1.6 rev. 180103 for 9.0.zip
-a----         2/9/2018  12:37 PM        3534996 Sitecore PowerShell Extensions-4.7.2 for Sitecore 8.zip
-a----        1/27/2018   8:04 PM           7873 Sitecore.Commerce.Engine.DB.dacpac
```

最後に `SCJ-Deploy-Sitecore-Commerce.ps1` ファイルを `C:\deploy\SIF.Sitecore.Commerce.1.0.1748` に保存をして準備は完了です。

## SCJ-Deploy-Sitecore-Commerce.ps1 の変更

`SCJ-Deploy-Sitecore-Commerce.ps1` に記載されているパラメーターを設定をしてください。

```
    [string]$SiteName = "xp0",	
	[string]$SiteHostHeaderName = "sxa.storefront.com",	
	[string]$SqlDbPrefix = $SiteName,
```

ここで BraintreeAccount の Sandbox アカウントから取得した以下の項目を入力します。
```
		BraintreeAccount = @{
			MerchantId = ''
			PublicKey = ''
			PrivateKey = ''
```

## xConnect の停止

インストール中、xConnect のインスタンスを止める必要があるため、IIS の管理画面から停止してください。

## インストールスクリプトを実行


