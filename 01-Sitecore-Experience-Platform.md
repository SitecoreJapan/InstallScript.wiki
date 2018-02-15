# インストール手順
検証済みのバージョンは 9.0 update ( 9.0.1 ) になります。

## 環境を整える
今回は以下の環境で構築をします。

* Windows Server 2016 Standard
* SQL Server 2016 Service Pack 1 + [SQL Server Management Studio](https://docs.microsoft.com/ja-jp/sql/ssms/download-sql-server-management-studio-ssms)
* IIS 10.0
* .NET Framework 4.6

設定の変更などで便利なので Visual Studio Code も入れておきましょう。

* [Visual Studio Code](https://code.visualstudio.com/download)

以下のモジュールをインストールします。
* [Java 64bit](https://www.java.com/ja/download/manual.jsp)
* [Win64 OpenSSL v1.1.0g](http://slproweb.com/products/Win32OpenSSL.html)
* [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx)

Web Platform Installer をインストールした後、以下のモジュールをインストールします
* URL Rewrite 2.1
* Web Deploy 3.6 for Hosting

## Solr のインストール
Solr のインストールに関しては PowerShell を利用してサービス化することができます。

* 作業フォルダ : c:\project\solr
* コピーするファイル： [InstallSolr.ps1](https://github.com/SitecoreJapan/InstallScript/blob/master/solr/install-solr.ps1)

スクリプトを上記のフォルダにコピーをして、実行することで Solr 6.2.2 のサービス設定が完了します。

## Sitecore Install Framework のインストール

```
Register-PSRepository -Name "SitecoreGallery" -SourceLocation "https://sitecore.myget.org/F/sc-powershell/api/v2/" -InstallationPolicy Trusted
```

## Sitecore Experience Platform 9.0.1 インストール準備

* [Packages for XP Single](https://dev.sitecore.net/Downloads/Sitecore_Experience_Platform/90/Sitecore_Experience_Platform_90_Update1.aspx)


