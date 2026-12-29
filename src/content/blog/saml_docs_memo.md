---
title: SAMLの仕様書、どこから読めばいいの？
date: "2026-12-30"
description: SAML の文書の集め方を AI に聞いてみたメモです。
tags: [saml, メモ]
---

SAML の実装記事を書いていると、XML Signature、SAML Core、SAML Profiles を行ったり来たりしてこんがらがってきます。
そこで、 Claude Code に聞いてみたことを軽くメモしておきます。

> [!WARNING]
> 大前提として、 SAML SSO は自作するべきではないです。これは学習のために自作するとしたら、という話です。

## 聞いたこと

> 大前提としてSAML SSOなどを自作するべきではないのはわかっているけど、もし自作するとなったときこういった散らばった知見、文書をどのように集めるべき？なにかマニュアルのような文書があるの？

## 返ってきた提案

実装手順を1冊にまとめた公式マニュアルは、 Claude の知る限り無いそうです。
仕様が役割ごとに分かれているので、次の順にたどると集めやすいとのことでした。

1. 全体像を掴む: [SAML 2.0 Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) (マニュアルに一番近い解説文書)
2. 作る範囲を決める: [Conformance](https://docs.oasis-open.org/security/saml/v2.0/saml-conformance-2.0-os.pdf) (IdP や SP を名乗るために必要な機能)
3. 使う場面の Profile を読む: 今回なら [SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) のブラウザ SSO 。そこから参照されている Core 、 Bindings 、 XML Signature の節をたどる
4. 守りを確認する: [Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) と [OWASP の SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html)
5. 訂正を確認する: [Errata](https://docs.oasis-open.org/security/saml/v2.0/errata05/os/saml-v2.0-errata05-os.pdf)

実際のサービス同士をつなぐときの推奨設定は、 [SAML2int](https://kantarainitiative.github.io/SAMLprofiles/saml2int.html) という相互運用向けのプロファイルにあるそうです。

## まとめ

端から全部読むのではなく、 Profile を起点に必要な節をたどれば良さそうです。
実装記事の続きも、この順番を頭に置いて書いていこうと思います。
