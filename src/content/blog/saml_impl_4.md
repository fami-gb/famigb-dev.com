---
title: CSの基礎すらままならないけど、SAMLを理解してみる#4
date: "2026-12-29"
description: Assertion の署名と、その検証を学びました(攻撃もあるよ)。
tags: [saml, sign, signature]
---

## 前回のあらすじ

前回は署名のない Assertion を作成しました。 `Conditions` で Assertion の有効条件を確認したり、 `AuthnStatement` で認証方法を確認したりしましたが、 Assertion は IdP から SP へブラウザを経由するので改竄されてしまう可能性があります。
そこで今回は、 IdP で Assertion に署名をして、 SP でその署名を検証してみます。

## 目標

Assertion に署名を埋め込み、署名された Assertion を検証して、改竄を見破れるようにします。  
今回は実際に攻撃もしてみます。

```sh
uv run --with cryptography check.py
# ✅ step3 になれば OK
```

## 前提

### 名前空間


前回の Assertion のルート要素には `xmlns="urn:oasis:names:tc:SAML:2.0:assertion"` がありました。
これが**名前空間**です。

XML の要素名は自由に付けられるので、`Issuer` のような名前は他の規格ともぶつかります。そこで区別するために、名前空間を使います。  
署名の要素は、SAML とは別の XML 署名の名前空間 `http://www.w3.org/2000/09/xmldsig#` に属しています[^12]。
このあとのコードでは、それぞれ `NS` と `DSIG` という定数にしています。

Python で読み込むと、要素名は `{名前空間}要素名` になります。

```py
>>> xml = '<Assertion xmlns="urn:oasis:names:tc:SAML:2.0:assertion"></Assertion>'
>>> root = ET.fromstring(xml)
>>> root.tag
'{urn:oasis:names:tc:SAML:2.0:assertion}Assertion'
```

### base64

ハッシュも署名もバイト列です。中には `\x00` のような、文字として表せないバイトがあり UTF-8 として不正な並びになることがあるので、テキスト形式の XML にはそのまま埋め込めません。

そこで **base64** を使います。バイト列を、英数字と `+` `/` の64種類の文字だけで表す方法です。
以下の例のように、3バイトごとに4文字に変換します。 RSA(256バイト) では 1 バイト余るので `0` 埋めと `=` 埋めで `xx==` のような形になります。


```py
>>> base64.b64encode(b"fam")
b'ZmFt'
>>> base64.b64encode(b"\x00\xff\x10")
b'AP8Q'
>>> len(base64.b64encode(sig)) # sig は256バイトの署名
344 # ceil(256 / 3) * 4
```

## 署名をする

> [!important]
> ブラウザを使用した SSO で Response を POST で返す場合、 Assertion への署名は必須です。[^4145]  
> Response は [当ブログの#0](https://2424013.xyz/blog/saml_impl_0/#%E3%81%9D%E3%82%82%E3%81%9D%E3%82%82saml%E3%81%A8%E3%81%AF) のダイアグラムをご参照ください。

署名は Assertion の中に埋め込みます。[^541]

### 手順

以下の手順で署名を Assertion に埋め込みます。

1. 署名を入れる前の Assertion を正規化し、ハッシュを取り `digest_value` とする(`DigestValue` に入れる)
2. `<DigestValue>` 等を含めた `<SignedInfo>` を作り、それを正規化して署名したものを `sig_value` とする(`<SignatureValue>` に入れる)
3. `<SignedInfo>` と `<SignatureValue>` を `<Signature>` にまとめる
4. `<Signature>` を `<Issuer>` の後に入れる [^233]

1 が Assertion の中身が変わっていないことの証明で、2 で Assertion が本人によるものであることを保証していますね(ハッシュと署名は[当ブログの#1](https://2424013.xyz/blog/saml_impl_1) で扱っています。)

`<SignedInfo>` には、`<DigestValue>` の他にどの方式で処理したかも書きます。方式の名前は URI で表します。
長い上に複数回使うので定数にしておきます。

```py
C14N_ALG = "http://www.w3.org/2001/10/xml-exc-c14n#"
SIG_ALG = "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"
DIGEST_ALG = "http://www.w3.org/2001/04/xmlenc#sha256"
ENVELOPED_ALG = DSIG + "enveloped-signature"
```

### 署名の埋め込み

手順を踏まえて、 Assertion を署名する `sign_assertion()` を実装すると以下のようになります。


```py
def sign_assertion(private_key, assertion_xml: str) -> str:
    # 1 の操作(c14n/hash)
    canonicalized_assertion = c14n(assertion_xml)
    digest_value = base64.b64encode(hashlib.sha256(canonicalized_assertion).digest()).decode()

    # <Assertion ... ID="..."> の ID から取る
    assertion_id = ET.fromstring(assertion_xml).get("ID")

    # 2 の 操作(c14n/sign)
    signed_info = (
        f'<SignedInfo xmlns="{DSIG}">'
        f'<CanonicalizationMethod Algorithm="{C14N_ALG}"/>'
        f'<SignatureMethod Algorithm="{SIG_ALG}"/>'
        f'<Reference URI="#{assertion_id}">'
        f'<Transforms><Transform Algorithm="{ENVELOPED_ALG}"/><Transform Algorithm="{C14N_ALG}"/></Transforms>'
        f'<DigestMethod Algorithm="{DIGEST_ALG}"/>'
        f'<DigestValue>{digest_value}</DigestValue>'
        f'</Reference>'
        f'</SignedInfo>'
    )
    sig_value = base64.b64encode(sign(private_key, c14n(signed_info))).decode()

    # 3 の操作
    sig = (
        f'<Signature xmlns="{DSIG}">{signed_info}'
        f'<SignatureValue>{sig_value}</SignatureValue>'
        f'</Signature>'
    )

    # 4 の操作
    return assertion_xml.replace("</Issuer>", "</Issuer>" + sig, 1)
```

`<SignedInfo>` の中のタグは次の表にある役割があります。 `<Transforms>` 以外は必須で、順番があります。 [^43][^433]

| 要素 | 意味 |
| --- | --- |
| `CanonicalizationMethod` | `SignedInfo` を正規化する方式 |
| `SignatureMethod` | 署名の方式。ここでは RSA と SHA-256 |
| `Reference` | 何に署名したか。`Transforms`、`DigestMethod`、`DigestValue` を含む |
| `Transforms` | ハッシュを取る前に行う処理。`Signature` を取り除く変換(enveloped signature)と正規化 |
| `DigestMethod` | ハッシュの方式。ここでは SHA-256 |

`<Reference>` は `<SignedInfo>` でちょうど 1 つで、署名対象の Assertion の ID を指さなければなりません。[^542]  

`<Transforms>` には、 enveloped signature の変換と Exclusive C14N の変換以外を入れないことが推奨されています。 [^544]  

また、正規化の方式は Exclusive C14N としましたが、[当ブログ#2](https://2424013.xyz/blog/saml_impl_2) で扱ったとおり 使用している C14N 2.0 は 別の仕様です。
違いは、使用されていない名前空間を排除するか否かです(Exclusive C14N は排除する)。
しかし当ブログにおいて、名前空間 が各タグに複数出てこないため Exclusive C14N と C14N 2.0 の扱いは変わりません。  
なので**練習用としてはギリ OK**...? だと思います。


### 埋め込んだ署名

署名を埋め込んだ `<Signature>` 要素は以下のようになります。  
(秘密鍵は [当ブログ#1](https://2424013.xyz/blog/saml_impl_1/#%E5%AE%9F%E9%9A%9B%E3%81%AB%E6%9B%B8%E3%81%84%E3%81%A6%E3%81%BF%E3%82%8B) で作成した `generate_keypair()` を使い、 XML は前回の `build_assertion()` を使うと簡単に検証できます。)

```xml
~~~省略
<Assertion ... ID="_69ce1a1c7de63f8a74fe0bf03dc12a206d08d12d" ... >
~~~
<Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
  <SignedInfo xmlns="http://www.w3.org/2000/09/xmldsig#">
    <CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
    <SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
    <Reference URI="#_69ce1a1c7de63f8a74fe0bf03dc12a206d08d12d">
      <Transforms>
        <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
        <Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
      </Transforms>
      <DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
      <DigestValue>b1CpEuk4xiSZYoeFntSigC95CqspNbF0ql3QhNfnmSQ=</DigestValue>
    </Reference>
  </SignedInfo>
  <SignatureValue>WXhCYbe/M7ZVZV...G1s3zyVhXs9P0GeFkPxqw==</SignatureValue>
</Signature>
~~~
```

(見やすさのため改行を入れています。)

上で述べたルールに従っていることが分かると思います。

## 検証をする

> [!important]
> SP は署名があれば必ず検証し、不正なら Assertion の中身を信用してはいけません。[^233-2]

### 手順

1. `<SignedInfo>` に書かれた方式と `<Reference>` を確かめる
2. Assertion から `<Signature>` 要素を取り除く
3. 残りを正規化してハッシュを取り、`<SignedInfo>` の中の `<DigestValue>` と一致するか確かめる
4. `<SignedInfo>` を正規化し、`<SignatureValue>` を IdP の公開鍵で検証する

### 検証コードの実装

`<SignedInfo>` の中は順番が決まっているので、方式を現れる順に並べます。

```py
ALGORITHMS = [C14N_ALG, SIG_ALG, ENVELOPED_ALG, C14N_ALG, DIGEST_ALG]
```

```py
def verify_assertion_signature(public_key, signed_xml: str) -> bool:
    ET.register_namespace("", NS)
    root = ET.fromstring(signed_xml)
    sig = root.find(f"{{{DSIG}}}Signature")
    info = None if sig is None else sig.find(f"{{{DSIG}}}SignedInfo")

    if info is None:
        return False

    # 1 の操作
    # 書かれた方式をそのまま信じず、固定の方式と同じかを確かめる
    if [e.get("Algorithm") for e in info.iter() if e.get("Algorithm")] != ALGORITHMS:
        return False

    references = info.findall(f"{{{DSIG}}}Reference")

    # ルート要素の ID と Reference の URI が同じか確かめる(Reference の制約)
    if len(references) != 1 or references[0].get("URI") != f'#{root.get("ID")}':
        return False

    # 署名されないデータの置き場を認めない
    if sig.find(f"{{{DSIG}}}Object") is not None:
        return False

    # 2 の操作(Signature の除外)
    # Signature の後ろの改行やインデントが一緒に消えないように移す
    prev = list(root)[list(root).index(sig) - 1]
    prev.tail = (prev.tail or "") + (sig.tail or "")
    root.remove(sig)

    digest = base64.b64encode(hashlib.sha256(c14n(ET.tostring(root, encoding="unicode"))).digest()).decode()
    # 署名で守られているのは SignedInfo の中だけなので、DigestValue は必ずそこから読む
    digest_value = references[0].findtext(f"{{{DSIG}}}DigestValue")

    # 3 の操作
    if digest != digest_value:
        return False

    # 名前空間に ns0: という接頭辞がつかないように指定する
    ET.register_namespace("", DSIG)

    signed_info = ET.tostring(info, encoding="unicode")
    signature_value = base64.b64decode(sig.findtext(f"{{{DSIG}}}SignatureValue", ""))
    # 4 の操作
    return verify(public_key, c14n(signed_info), signature_value)
```

仕様では、検証する側が `URI` に書かれた ID の要素を文書の中から探し、その要素を検証します。  
今回の `verify_assertion_signature()` は要素を探さず、受け取った Assertion の ID と `URI` が同じかを確かめるだけにしています。  
本来の仕様では1つの `Response` に複数の Assertion を入れられるため、この実装だけでは不十分です。

```py
if len(references) != 1 or references[0].get("URI") != f'#{root.get("ID")}':
    return False
```

## 実際に動かしてみる

例のごとく、`build_assertion()` と `generate_keypair()` で署名された Assertion を作ってあげれば検証できます。

```python
### 準備
>>> xml = build_assertion(色々)
>>> priv, pub = generate_keypair()
>>> signed = sign_assertion(priv, xml)
###

>>> verify_assertion_signature(pub, signed)
True
```

検証が通るようになったので、攻撃者の気持ちで書き換えてみます。

**攻撃1: NameID を書き換える**

```python
>>> verify_assertion_signature(pub, signed.replace(">alice<", ">admin<"))
False
```

Assertion の中身が変わったので、ハッシュが `<DigestValue>` と一致しません。

**攻撃2: ハッシュも計算し直して、`<DigestValue>` を差し替える**

```python
>>> verify_assertion_signature(pub, tampered_with_new_digest)
False
```

今度は `<DigestValue>` が変わったので、`<SignedInfo>` が変わります。`<SignedInfo>` は IdP の秘密鍵で署名されているので、`<SignatureValue>` と合いません。

**攻撃3: 自分の秘密鍵で署名し直す**

```python
>>> evil_priv, _ = generate_keypair()
>>> verify_assertion_signature(pub, sign_assertion(evil_priv, admin_assertion))
False
```

署名はできますが、SP が持っているのは IdP の公開鍵です。攻撃者の秘密鍵で作った署名は、IdP の公開鍵では検証できません。

**攻撃4: 計算し直したハッシュを `<SignedInfo>` の外に足す**

攻撃2は `<SignedInfo>` の中の `<DigestValue>` が変わったのでだめでした。では、`<SignedInfo>` には触らず、`<Signature>` の中の別の場所に、計算し直した `<DigestValue>` を足すとどうなるでしょうか。

```python
>>> verify_assertion_signature(pub, tampered_with_digest_outside)
False
```

無論、検証側の実装では `digest_value = references[0].findtext(f"{{{DSIG}}}DigestValue")` となっているため `<SignedInfo>` の `<Reference>` まで探し改竄された `<DigestValue>` を無視します。

この攻撃を用意した理由は、最初実装したときに `sig.find(".//{{{DSIG}}}DigestValue")` と書いてしまい、先程の攻撃をまんまと通してしまったからです。

## まとめ

攻撃を自演することで何のための仕様か体験しながら理解することが出来ました(実装の穴にも気づけました...)。

Assertion はハッシュで、ハッシュは署名で、署名は IdP の秘密鍵で守られていることが分かりました。  
また、署名で守られた値だけを使えば、IdP の秘密鍵を持っていない限り、改竄を見破れることも分かりました。

これで今回の課題と [当ブログ#0](https://2424013.xyz/blog/saml_impl_0/#%E3%81%9D%E3%82%82%E3%81%9D%E3%82%82saml%E3%81%A8%E3%81%AF) で疑問に思った 「ブラウザを経由させてやりとりするのは危険そう」 という問いに、「改竄はできるが検証で弾ける」 という答えを出せました。

答えは出ましたが、まだ続きます笑

[^12]: [SAML Core 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=8) 1.2 Schema Organization and Namespaces `Also imported into both schemas is the schema for XML Signature [XMLSig], which is associated with the following XML namespace: http://www.w3.org/2000/09/xmldsig#`

[^4145]: [SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf#page=20) 4.1.4.5 POST-Specific Processing Rules `If the HTTP POST binding is used to deliver the <Response>, the enclosed assertion(s) MUST be signed.`

[^541]: [SAML Core 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=68) 5.4.1 Signing Formats and Algorithms `Unless a profile specifies an alternative signature mechanism, any XML Digital Signatures MUST be enveloped.`

[^233]: [SAML Core 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=15) 2.3.3 Element `Assertion` schema fragment の `<sequence>` より

[^43]: [XML Signature](https://www.w3.org/TR/2002/REC-xmldsig-core-20020212/#sec-SignedInfo) 4.3 The `SignedInfo` Element の Schema Definition の `<sequence>` より

[^433]: [XML Signature](https://www.w3.org/TR/2002/REC-xmldsig-core-20020212/#sec-Reference) 4.3.3 The `Reference` Element の Schema Definition より

[^542]: [SAML Core 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=69) 5.4.2 References `Signatures MUST contain a single <ds:Reference> containing a same-document reference to the ID attribute value of the root element of the assertion or protocol message being signed.`

[^544]: [SAML Core 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=69) 5.4.4 Transforms `Signatures in SAML messages SHOULD NOT contain transforms other than the enveloped signature transform or the exclusive canonicalization transforms.`

[^233-2]: [SAML Core 2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf#page=15) 2.3.3 Element `If such a signature is used, then the <ds:Signature> element MUST be present, and a relying party MUST verify that the signature is valid (that is, that the assertion has not been tampered with) in accordance with [XMLSig]. If it is invalid, then the relying party MUST NOT rely on the contents of the assertion.`
