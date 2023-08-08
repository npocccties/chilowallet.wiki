VC発行リクエスト時に送信するManifestURLは、ソースコード上で
バッジの種類によって分岐されている。

## バッジの種類 ①
- https://www.credly.com/org/project-management-institute/badge/project-management-professional-pmp
- https://moodle.selmid.me/badges/badgeclass.php?id=2
- https://moodle.selmid.me/badges/badgeclass.php?id=3

decodeしたjwtの中身
ヘッダー
```
{
  "alg": "ES256K",
  "kid": "did:web:www.zkip.site#186853211f80462e8101f8e6d2adcbc5vcSigningKey-6a101",
  "typ": "JWT"
}
```
ペイロード
```
{
  "id": "61ba9848-ccab-a0d5-8242-17348cab3952",
  "display": {
    "locale": "en-US",
    "contract": "https://beta.did.msidentity.com/v1.0/tenants/516c4fed-1f7f-4b23-b9f3-d80b44a2e5bf/verifiableCredentials/contracts/61ba9848-ccab-a0d5-8242-17348cab3952/manifest",
    "card": {
      "title": "Project Management Professional (PMP)",
      "issuedBy": "Project Management Institute",
      "backgroundColor": "#FFFFFF",
      "textColor": "#000000",
      "logo": {
        "uri": "https://images.credly.com/images/260e36dc-d100-45c3-852f-9d8063fa71e6/pmp-600px.png",
        "description": "PMP Logo"
      },
      "description": "Earners of the globally-recognized Project Management Professional (PMP) have demonstrated their extensive knowledge and mastery of project management concepts, tasks, and techniques that are applicable across virtually any industry and methodology. Earners are able to speak and understand the global language of project management. Individuals that earn this certification have demonstrated the knowledge and skills needed to initiate, plan, execute, monitor and control, and close a project."
    },
    "consent": {
      "title": "Do you want to get your Verified Credential PMP card?",
      "instructions": "Show your verified Open Badge to get your card."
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
      "vc.credentialSubject.openbadge": {
        "type": "String",
        "label": "Open Badge"
      },
      "vc.credentialSubject.issued": {
        "type": "String",
        "label": "issued"
      },
      "vc.credentialSubject.expire": {
        "type": "String",
        "label": "expire"
      }
    },
    "id": "display"
  },
  "input": {
    "credentialIssuer": "https://beta.did.msidentity.com/v1.0/tenants/516c4fed-1f7f-4b23-b9f3-d80b44a2e5bf/verifiableCredentials/issue",
    "issuer": "did:web:www.zkip.site",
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
              "indexed": true
            },
            {
              "claim": "openbadge",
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
  "iss": "did:web:www.zkip.site",
  "iat": 1687243252
}
```

## バッジの種類 ②
- https://moodle.selmid.me/badges/badgeclass.php?id=1
- https://www.credly.com/org/idpro/badge/cidpro-certified-foundation-level
- いずれもあてはまらない場合

decodeしたjwtの中身
ヘッダー
```
{
  "alg": "ES256K",
  "kid": "did:web:www.zkip.site#186853211f80462e8101f8e6d2adcbc5vcSigningKey-6a101",
  "typ": "JWT"
}
```

ペイロード
```
{
  "id": "98ae2e87-98d8-30fd-78ad-590ec61e5a6d",
  "display": {
    "locale": "en-US",
    "contract": "https://beta.did.msidentity.com/v1.0/tenants/516c4fed-1f7f-4b23-b9f3-d80b44a2e5bf/verifiableCredentials/contracts/98ae2e87-98d8-30fd-78ad-590ec61e5a6d/manifest",
    "card": {
      "title": "testBadge",
      "issuedBy": "New Site",
      "backgroundColor": "#ffffff",
      "textColor": "#000000",
      "logo": {
        "uri": "https://moodle.selmid.me/pluginfile.php/1/badges/badgeimage/1/f3",
        "description": "{REPLACE-WITH-DESCRIPTION-OF-LOGO}"
      },
      "description": "test badge"
    },
    "consent": {
      "title": "Do you want to get your Verified Credential testBadge card?",
      "instructions": "Show your verified Open Badge to get your card."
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
    "credentialIssuer": "https://beta.did.msidentity.com/v1.0/tenants/516c4fed-1f7f-4b23-b9f3-d80b44a2e5bf/verifiableCredentials/issue",
    "issuer": "did:web:www.zkip.site",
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
              "indexed": true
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
  "iss": "did:web:www.zkip.site",
  "iat": 1687500857
}
```