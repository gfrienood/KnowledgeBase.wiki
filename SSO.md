1.
SAML（SP-Initiatedフロー）：サービスプロバイダー（SP）は、AuthnRequest（認証要求）を添えてユーザーをIdPへリダイレクトします。IdPはユーザーを認証し、ユーザー属性を含む署名付きアサーションを生成した後、HTTP-POSTを使用してSPのACS（Assertion Consumer Service）へ返します。SPは署名とアサーション条件を検証し、アクセスを許可します。このフローでは通常、複数回のブラウザリダイレクトが発生し、XMLの処理も必要になります。

2.
OIDC（PKCEを使用したAuthorization Code Flow）：アプリは、必要なスコープとPKCEのコードチャレンジを含めて、ユーザーをIdPの認可エンドポイントへリダイレクトします。認証とユーザーの同意が完了すると、IdPは認可コードを返します。アプリは、この認可コードとPKCEベリファイアを使用して、IDトークンとアクセストークンを取得します。また、クライアントの種類やIdPのポリシーによっては、リフレッシュトークンも受け取ることがあります。その後、JWTの署名を検証し、クレーム（iss、aud、exp）を確認すれば認証処理は完了です。最新のプラットフォームではJSONやJWTが標準でサポートされているため、一般的にこのフローはSAMLに比べて実装が容易です。

3.

https://auth0.com/jp/intro-to-iam


用語:
TOTP = Time-Based One-Time Password

FIDO2 / WebAuthn キー Fast IDentity Online

PKCE（Proof Key for Code Exchange）

JSON Web Token（JWT）

