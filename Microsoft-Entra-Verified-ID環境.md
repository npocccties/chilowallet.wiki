credentialwallet_gatewayアプリケーションを実際に動かすにあたって、Microsoft Entra（Azure AD）の環境構築が必要となる。
ここでは公式ドキュメントを参照しつつ、手順を記載する。

公式Doc: https://learn.microsoft.com/ja-jp/azure/active-directory/verifiable-credentials/verifiable-credentials-configure-tenant

# 環境構築でやること（リスト）

## 前提

- Azureへの登録
- Azureサブスクリプションが適用されたAzureテナントを作成する
    
    - サブスクリプション
        - 支払いを行う単位
    - テナント
        - Azure AD内の、ユーザーやアプリケーションをひとまとめにした「グループ」のようなもの
    
## サービスエンドポイント準備

- 任意のドメインでWebサーバーを作る
- did:webを使う場合はdid documentも公開
- ./well-known というパスで以下のURLにアクセスできる必要がある
    - `https://<Verified IDのドメイン>/.well-known/did.json`
    - `https://<Verified IDのドメイン>/.well-known/did-configuration.json`

## Key Vaultの作成

- Azure Portalから 「リソースの作成」 > 「Key Vault」
- キーコンテナを作成
- アクセスポリシーの設定
    - Entra Verified IDの設定を行う管理ユーザーへ「署名」権限を付与

## Verified ID

- Entra管理センター（[https://entra.microsoft.com/#home](https://entra.microsoft.com/#home)）にアクセス
- Verified IDの初期設定を行う
    - 組織名
    - ドメイン（サービスエンドポイントでアクセスするURL）
    - キーコンテナ（Key Vaultで作成したKey Vault）
- 「分散化IDの登録」より、DID Documentの登録を行う
- 「ドメインの所有権を確認」でドメインを確認する
- 「検証可能な資格情報」 > 「資格情報」より、資格情報の追加
    - カスタム資格情報を作成
        - 表示の定義、ルールの定義を入力
        
ルール定義に関しては、下記のようにOpenBadgeの発行情報を含んだ形でのルール定義を行う

manifestfileの定義例

{xxx} は各環境に合わせて設定される値

```
{
  "id": "5cf0d8f2-1e74-a87f-4a62-48df72c0da2c",
  "display": {
    "locale": "en-US",
    "contract": "https://beta.did.msidentity.com/v1.0/tenants/{xxx}/verifiableCredentials/contracts/{xxx}/manifest",
    "card": {
      "title": "test badge",
      "issuedBy": "New Site",
      "backgroundColor": "#ffffff",
      "textColor": "#000000",
      "logo": {
        "uri": "https://{任意のロゴのURL}",
        "description": "{REPLACE-WITH-DESCRIPTION-OF-LOGO}"
      },
      "description": "test badge"
    },
    "consent": {
      "title": "Do you want to get your Verified Credential testBadge card?",
      "instructions": "Show your verified Open Badge to get your card"
    },
    "claims": {
      "vc.credentialSubject.photo": {
        "type": "image/jpg;base64url",
        "label": "Badge picture"
      },
      "vc.credentialSubject.email": {
        "type": "String",
        "label": "Email Address"
      },
      "vc.credentialSubject.verificationURL": {
        "type": "String",
        "label": "Verification URL"
      },
      "vc.credentialSubject.issued": {
        "type": "String",
        "label": "issued date"
      },
      "vc.credentialSubject.expire": {
        "type": "String",
        "label": "expiration date"
      }
    },
    "id": "display"
  },
  "input": {
    "credentialIssuer": "https://beta.did.msidentity.com/v1.0/tenants/{xxx}/verifiableCredentials/issue",
    "issuer": "did:web:{xxx}",
    "attestations": {
      "idTokens": [
        {
          "id": "https://self-issued.me",
          "encrypted": false,
          "claims": [
            {
              "claim": "photo",
              "required": false,
              "indexed": false
            },
            {
              "claim": "email",
              "required": false,
              "indexed": false
            },
            {
              "claim": "verificationURL",
              "required": false,
              "indexed": false
            },
            {
              "claim": "issued",
              "required": false,
              "indexed": false
            },
            {
              "claim": "expire",
              "required": false,
              "indexed": false
            }
          ],
          "required": false,
          "configuration": "https://self-issued.me",
          "client_id": "",
          "redirect_uri": ""
        }
      ]
    },
    "id": "input"
  },
  "iss": "did:web:{xxx}",
  "iat": 1691377742
}
```


## アプリケーションをAzure ADに登録する

- Azure Portal > 「アプリの登録」より、アプリケーションの登録を行う
- APIアクセス許可を追加する
    - 所属する組織で使用しているAPI > `Verifiable Credentials Service Request`
- 証明書とシークレット > 新しいクライアントシークレットを選択し、登録
    - シークレットの「値」を控えておく