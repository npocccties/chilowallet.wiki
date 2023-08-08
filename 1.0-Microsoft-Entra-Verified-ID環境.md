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

表示の定義（ロゴは仮でHTMLの画像に設定）
```
{
  "locale": "en-US",
  "card": {
    "backgroundColor": "#ffffff",
    "description": "test badge",
    "issuedBy": "New Site",
    "textColor": "#000000",
    "title": "test badge",
    "logo": {
      "description": "{REPLACE-WITH-DESCRIPTION-OF-LOGO}",
      "uri": "https://www.w3.org/html/logo/downloads/HTML5_Logo_512.png"
    }
  },
  "consent": {
    "instructions": "Show your verified Open Badge to get your card",
    "title": "Do you want to get your Verified Credential testBadge card?"
  },
  "claims": [
    {
      "claim": "vc.credentialSubject.photo",
      "label": "Badge picture",
      "type": "image/jpg;base64url"
    },
    {
      "claim": "vc.credentialSubject.email",
      "label": "Email Address",
      "type": "String"
    },
    {
      "claim": "vc.credentialSubject.verificationURL",
      "label": "Verification URL",
      "type": "String"
    },
    {
      "claim": "vc.credentialSubject.issued",
      "label": "issued date",
      "type": "String"
    },
    {
      "claim": "vc.credentialSubject.expire",
      "label": "expiration date",
      "type": "String"
    }
  ]
}
```
ルールの定義
```
{
  "attestations": {
    "idTokenHints": [
      {
        "mapping": [
          {
            "outputClaim": "photo",
            "required": false,
            "inputClaim": "photo",
            "indexed": false
          },
          {
            "outputClaim": "email",
            "required": false,
            "inputClaim": "email",
            "indexed": false
          },
          {
            "outputClaim": "verificationURL",
            "required": false,
            "inputClaim": "verificationURL",
            "indexed": false
          },
          {
            "outputClaim": "issued",
            "required": false,
            "inputClaim": "issued",
            "indexed": false
          },
          {
            "outputClaim": "expire",
            "required": false,
            "inputClaim": "expire",
            "indexed": false
          }
        ],
        "required": false
      }
    ]
  },
  "validityInterval": 2592000,
  "vc": {
    "type": [
      "OpenBadgeV2"
    ]
  }
}
```


## アプリケーションをAzure ADに登録する

- Azure Portal > 「アプリの登録」より、アプリケーションの登録を行う
- APIアクセス許可を追加する
    - 所属する組織で使用しているAPI > `Verifiable Credentials Service Request`
- 証明書とシークレット > 新しいクライアントシークレットを選択し、登録
    - シークレットの「値」を控えておく