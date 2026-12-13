---
title: "リリース: Exchange Server Subscription Edition Cumulative Update 1"
date: 2026-12-13 23:41
tags:
- Exchange
---

※ この記事は、[Released: Exchange Subscription Edition (SE) Cumulative Update 1](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

本日、Exchange Server Subscription Edition (Exchange SE) の累積更新プログラム 1 (CU1) の提供を発表します。

Exchange SE CU1 には、新機能、お客様から報告された問題の修正、および以前にリリースされたセキュリティ更新プログラム (SU) が含まれています。

CU1 には、Exchange SE の最初のリリースから 2026 年 10 月までのセキュリティ変更が含まれています。完全に最新の状態にするには、CU1 のインストール後に [Exchange SE CU1 向けの最新の SU](https://learn.microsoft.com/exchange/new-features/build-numbers-and-release-dates#exchange-server-se) をインストールしてください。

修正の完全な一覧は CU1 の KB 記事に記載されていますが、ここでは CU1 の重要な変更点も紹介します。

#### Exchange SE CU1 以降専用の新しいプロダクト キーが必要

Exchange SE の最初のリリース (Release to Manufacture、RTM) では、[Exchange Server 2019 からのインプレース アップグレードを容易にするため](/blog/why-in-place-upgrade-from-exchange-2019-to-exchange-se-is-low-risk/)、新しいプロダクト キーは必要ありませんでした。Exchange SE RTM では、Exchange 2019 からのインプレース アップグレードと新規インストールの両方で Exchange 2019 のプロダクト キーを使用できました。

Exchange SE CU1 以降では、Exchange 2019 の Standard または Enterprise のプロダクト キーを使用していたすべての Exchange SE サーバーに、新しいプロダクト キーを入力する必要があります。プロダクト キーを入力しない場合、サーバーは[機能が制限された試用モード](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/enter-product-key)になることがあります。一度新しいキーを入力すれば、その後の CU で再び変更する必要はありません。

次の場合、新しい Exchange SE CU1 プロダクト キーが必要です。

- Exchange 2019 または Exchange SE RTM (現在 Standard または Enterprise のキーを使用している場合) から Exchange CU1 以降へのインプレース アップグレード
- Exchange SE CU1 以降の新規インストール

関連する新しいドキュメントでは、新しいプロダクト キーの入手先も案内しています。[Exchange Server SE CU1 プロダクト キーへのアップグレード](https://learn.microsoft.com/Exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1)を参照してください。

#### サーバーの前提条件のモダン化

Exchange 2019 からのインプレース アップグレードを可能にするため、Exchange SE RTM ビルドでは Exchange 2019 からシステムの前提条件を変更しませんでした。

Exchange SE CU1 以降では、[Visual C++ v14 再頒布可能パッケージ](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version)が必要になり、[Unified Communications Managed API 4.0](https://www.microsoft.com/en-us/download/details.aspx?id=34992) は不要になりました。

Exchange サーバーを Exchange SE CU1 以降に更新した後、古いバージョンの Visual C++ 再頒布可能パッケージを削除できます。ただし、Exchange サーバー上の他のものが使用している場合を除きます。

[Exchange Server SE CU1 の前提条件](https://learn.microsoft.com/Exchange/plan-and-deploy/prerequisites)を参照してください。

#### TLS 1.3 のサポートに SMTP プロトコルを追加

CU1 以降、Exchange SE は Windows Server 2022 以降で、SMTP を含むすべてのプロトコルに対して TLS 1.3 をサポートします。Windows Server 2022 以降に CU1 をインストールすると、TLS 1.3 は既定で有効になります。CU1 のインストールによって既存の TLS 設定は変更されませんが、新しいサーバーにインストールする場合は、組織の要件に合わせて TLS 設定の調整が必要になることがあります。詳細は [Exchange Server の TLS 構成のベスト プラクティス](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration)を参照してください。

#### 楕円曲線暗号 (ECC) 証明書を既定で有効化

Exchange Server で ECC 証明書のサポートが最初にリリースされたとき、これらの証明書を使用するにはレジストリ キーを追加する必要がありました。Exchange SE CU1 以降では、このレジストリ キーは不要になりました。[Exchange Server におけるデジタル証明書と暗号化](https://learn.microsoft.com/exchange/architecture/client-access/certificates?view=exchserver-2019#elliptic-curve-cryptography-certificates-support-in-exchange-server)を参照してください。

#### 自己署名証明書の有効期間をカスタマイズ可能に

Exchange の自己署名証明書を更新するためのサポートされている方法は、[New-ExchangeCertificate](https://learn.microsoft.com/powershell/module/exchangepowershell/new-exchangecertificate?view=exchange-ps) コマンドレットを使用することです。これらの自己署名証明書の有効期間は、従来 5 年に固定されていました。CU1 以降、Exchange SE のお客様は、新しい *-NotBefore* および *-NotAfter* コマンドレット パラメーターを使用して、自己署名証明書の有効期間をカスタマイズできます。

#### 接続する EAS クライアントのバージョンを制御可能に

CU1 では、Exchange SE の管理者は設定のオーバーライドを作成して、非常に古いバージョンやサポートされていないバージョンの Exchange ActiveSync (EAS) クライアントが Exchange Server に接続するのをブロックできます。[クライアントのバージョンに基づく EAS アクセスのブロック](https://learn.microsoft.com/Exchange/clients/exchange-activesync/activesync-mailbox-access#block-eas-access-based-on-client-version)を参照してください。

#### サポート

長年にわたり、サポート (SU の提供や Microsoft サポートなど) を受けるには最新の CU またはその 1 つ前の CU を実行する必要があるという *N-1* サポート ポリシーを維持してきました。今後も同じポリシーを継続し、次の CU がリリースされるまで Exchange SE RTM と CU1 の両方にセキュリティ更新プログラムを提供します。ただし、ハイブリッド構成やオンプレミスのメールボックスにクラウド アーカイブを使用しているお客様は、引き続きサポートを受けるために最新の CU を実行する必要があります。

### リリースの詳細

このリリースの修正を説明する KB 記事と製品のダウンロード先は次のとおりです。

- Exchange Server SE Cumulative Update 1 (KB5086984)、[ダウンロード](https://www.microsoft.com/en-us/download/details.aspx?id=108945)

Exchange CU をインストールする前に、Exchange SE サーバーを必ず再起動してください。これにより、インストールを開始する前に、すべての Windows Server 更新プログラムが完全にインストールされます。

CU をインストールした後は、利用可能な [SU](https://learn.microsoft.com/exchange/new-features/build-numbers-and-release-dates#exchange-server-se) を必ず確認してインストールしてください。[Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) でも、追加の手順が必要かどうかを確認できます。

#### 追加情報

Microsoft は、すべてのお客様に対し、本番環境に適したインストール手順を決定するため、ラボ環境で更新プログラムの展開をテストすることを推奨します。

Active Directory の準備に関する情報は[こちら](https://learn.microsoft.com/exchange/plan-and-deploy/prepare-ad-and-domains)を参照してください。Exchange によるすべてのスキーマ変更は[こちら](https://learn.microsoft.com/Exchange/plan-and-deploy/active-directory/ad-schema-changes)で追跡されています。

インストールのベスト プラクティスについては、[Exchange を最新の累積更新プログラムにアップグレードする](https://learn.microsoft.com/Exchange/plan-and-deploy/install-cumulative-updates)を参照してください。

PowerShell またはコマンド プロンプトから無人モードで更新プログラムをインストールする場合は、Setup.exe の完全なパスを指定するか、CU を含むフォルダーから直接セットアップを実行するときにコマンドの前に「.」を付けてください。いずれも行わない場合、セットアップが実際には完了していなくても、正常に完了したと表示されることがあります。詳細は[こちら](https://learn.microsoft.com/exchange/troubleshoot/setup/ex2019-setup-does-not-run-correctly-started-powershell)を参照してください。

Exchange ハイブリッド展開を行っているお客様や、オンプレミスの Exchange 展開で Exchange Online Archiving を使用しているお客様は、製品のサポートを受けるために最新の CU を展開する必要があります。

この記事の公開時点では、ドキュメントのすべてが利用可能になっていない場合があります。

Exchange Server チーム
