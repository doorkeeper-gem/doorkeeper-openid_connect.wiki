# Configuration

Make sure you've [configured Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper#configuration) before continuing.

Verify your settings in `config/initializers/doorkeeper.rb`:

- `resource_owner_authenticator`
  - This callback needs to return a falsey value if the current user can't be determined:

    ```ruby
    resource_owner_authenticator do
      if current_user
        current_user
      else
        redirect_to(new_user_session_url)
        nil
      end
    end
    ```
- `grant_flows`
  - If you want to use `id_token` or `id_token token` response types you need to add `implicit_oidc` to `grant_flows`:

    ```ruby
    grant_flows %w(authorization_code implicit_oidc)
    ```

The following settings are required in `config/initializers/doorkeeper_openid_connect.rb`:

- `issuer`
  - Identifier for the issuer of the response (i.e. your application URL). The value is a case sensitive URL using the `https` scheme that contains scheme, host, and optionally, port number and path components and no query or fragment components.
  - You can either pass a string value, or a block to generate the issuer dynamically. The block receives `resource_owner`, `application`, and `request` so that the same configuration can serve both ID token issuance (where `resource_owner` and `application` are available) and the discovery endpoint (where only `request` is available):

    ```ruby
    # config/initializers/doorkeeper_openid_connect.rb
    Doorkeeper::OpenidConnect.configure do
      # ...
      issuer do |resource_owner, application, request|
        request&.base_url || "https://default.example.com"
      end
    end
    ```

  - For backward compatibility, blocks with arity 0, 1, or 2 are also accepted. An arity-1 block receives `request` from the discovery endpoint and `resource_owner` from the ID token context, while an arity-2 block always receives `resource_owner` and `application`.

  > [!Note]
  > **doorkeeper-openid_connect >= 2.0 with Doorkeeper >= 6.0:** if Doorkeeper itself is configured with an `issuer` (a top-level option added for RFC 8414 Authorization Server Metadata in [doorkeeper#1838](https://github.com/doorkeeper-gem/doorkeeper/pull/1838)), you can omit this setting — the Doorkeeper-level value is used as a fallback, since both identify the same authorization server. When both are configured, the OpenID Connect `issuer` takes precedence, and a warning is emitted at boot if the two values diverge.
  >
  > On doorkeeper-openid_connect 1.x, or on Doorkeeper versions without an `issuer` option, this setting remains required.

  > [!Note]
  > **The Doorkeeper `issuer` also switches on [RFC 9207](https://www.rfc-editor.org/rfc/rfc9207) Authorization Server Issuer Identification** (doorkeeper-openid_connect >= 2.0). While it is configured, `id_token` / `id_token token` authorization responses and OpenID Connect error redirects carry an `iss` parameter, and the discovery document advertises `authorization_response_iss_parameter_supported: true`. The parameter's value is the ID Token's `iss` claim, as RFC 9207 §2 requires. This mirrors the gating of Doorkeeper's own `CodeResponse`, so the authorization code flow and the OpenID Connect flows behave alike.
  >
  > When Doorkeeper has no `issuer` — including every Doorkeeper version that predates the option — nothing is emitted and the metadata flag is `false`, so there is no behavior change until you opt in. Because the two settings then describe the same server, a boot-time warning points out any divergence between them.
- `subject`
  - Identifier for the resource owner (i.e. the authenticated user). A locally unique and never reassigned identifier within the issuer for the end-user, which is intended to be consumed by the client. The value is a case-sensitive string and must not exceed 255 ASCII characters in length.
  - The database ID of the user is an acceptable choice if you don't mind leaking that information.
  - If you want to provide a different subject identifier to each client, use [pairwise subject identifier](http://openid.net/specs/openid-connect-core-1_0.html#SubjectIDTypes) with configurations like below.

    ```ruby
    # config/initializers/doorkeeper_openid_connect.rb
    Doorkeeper::OpenidConnect.configure do
    # ...
      subject_types_supported [:pairwise]

      subject do |resource_owner, application|
        # `application` can be nil — guard before dereferencing it, see the note below.
        raise "pairwise subjects require a client application" if application.nil?

        Digest::SHA256.hexdigest("#{resource_owner.id}#{URI.parse(application.redirect_uri).host}#{'your_secret_salt'}")
      end
    # ...
    end
    ```

  > [!Note]
  > The block receives `(resource_owner, application)`, and `application` is **not** guaranteed to be present: a token issued through Doorkeeper's `skip_client_authentication_for_password_grant` has no client application, so the argument is `nil`. The default subject ignores the argument and is unaffected, but a pairwise implementation dereferences it, and an unguarded `application.redirect_uri` raises `NoMethodError`. The ID Token path never reaches the block with a nil application — no ID Token is issued for an application-less token at all, since `aud` would be missing — but the **UserInfo endpoint** has no such precondition and calls the block for any token that resolves to an end user, so that is where the 500 appears. Decide explicitly what such a token should get: raise (as above, refusing to hand out a subject that cannot be scoped to a client), or fall back to a non-pairwise identifier.

- `signing_key`
  - Private key to be used for [JSON Web Signature](https://tools.ietf.org/html/draft-ietf-jose-json-web-signature-31).
  - You can generate a private key with the `openssl` command, see e.g. [Generate an RSA keypair using OpenSSL](https://en.wikibooks.org/wiki/Cryptography/Generate_a_keypair_using_OpenSSL).
  - You should not commit the key to your repository, but use an external file (in combination with `File.read`) and/or the [dotenv-rails](https://github.com/bkeepers/dotenv) gem (in combination with `ENV[...]`).
- `signing_algorithm`
  - The signing algorithm used for the ID token, which defaults to `:rs256`. The list of supported algorithms can be found [here](https://github.com/jwt/ruby-jwt#algorithms-and-usage)
  - When signing with an HMAC algorithm (`:hs256`, …), the JWKS endpoint omits the symmetric key from its response — publishing an HMAC JWK would expose the shared secret itself (2.0+).
- `resource_owner_from_access_token`
  - Defines how to translate the Doorkeeper access token to a resource owner model.

> [!Note]
> Both `signing_key` and `signing_algorithm` also accept callable objects (e.g. a lambda), which are evaluated on each call — useful for multi-tenant setups where the key or algorithm varies per request:
>
> ```ruby
> signing_key -> { current_tenant.private_key }
> signing_algorithm -> { current_tenant.algorithm }
> ```
>
> The callable is invoked without arguments, so whatever it reads has to be ambient — typically a thread-local such as `ActiveSupport::CurrentAttributes` set from a controller filter, which is how a per-request tenant key is usually wired up. That works, but it is indirect: the callable cannot see *which* token is being signed. When the key depends on the access token or the client rather than on the request, override `select_key` on a custom `id_token_class` instead (see `id_token_class` / `user_info_class` below) — it receives the token's context directly, and it keeps the `at_hash` digest bound to the algorithm actually used.

> [!Note]
> `signing_key` also accepts an array for key rotation. The first entry is the active key used to sign newly issued ID tokens; the remaining entries are still published in the JWKS so clients can validate tokens signed with a retired key during a rotation window. Callable forms returning an array are also supported.
>
> ```ruby
> signing_key [
>   File.read("config/keys/current.pem"),  # active, signs new tokens
>   File.read("config/keys/previous.pem"), # retired, exposed in JWKS only
> ]
> ```

The following settings are optional, but recommended for better client compatibility:

- `auth_time_from_resource_owner`
  - Returns the time of the user's last login, this can be a `Time`, `DateTime`, or any other class that responds to `to_i`
  - Used to populate the `auth_time` claim on the ID Token.
  - Used as a fallback for `max_age` enforcement when `auth_time_from_session` is not configured. **Note:** for multi-session deployments this is insecure (it returns the most recent login on _any_ device), and emits a deprecation warning — prefer `auth_time_from_session` below.
- `auth_time_from_session`
  - Returns the time the user authenticated for the *current* session. Required for correct `max_age` enforcement when the same user can hold multiple concurrent sessions (e.g. PC + smartphone) — `auth_time_from_resource_owner` cannot distinguish between sessions and would let a stale session inherit a fresh login from another device.
  - The block is executed in the controller's scope and receives `(session, request)`. Return value can be a `Time`, `DateTime`, or anything responding to `to_i`. Return `nil` to force reauthentication.

    ```ruby
    # Example: capture auth_time on the session at login,
    # and surface it here for the OIDC max_age check.
    auth_time_from_session do |session, _request|
      session[:auth_time]
    end
    ```
- `auth_time_from_access_token`
  - Derives the `auth_time` claim from the access token (i.e. per grant) instead of from the resource owner (per user). Useful when you store `auth_time` in a custom authentication-context record linked to the access token.
  - The block receives the access token and the return value can be a `Time`, `DateTime`, or anything responding to `to_i`. When configured, it takes precedence over `auth_time_from_resource_owner` for populating the `auth_time` claim on the ID Token.
  - **Note:** this only affects the `auth_time` claim on the ID Token; it is not used for `max_age` enforcement, which still resolves auth_time via `auth_time_from_session` / `auth_time_from_resource_owner`.

    ```ruby
    auth_time_from_access_token do |access_token|
      access_token.your_custom_authentication_context_record.auth_time
    end
    ```
- `reauthenticate_resource_owner`
  - Defines how to trigger reauthentication for the current user (e.g. display a password prompt, or sign-out the user and redirect to the login form).
  - Required to support the `max_age` and `prompt=login` parameters.
  - The block is executed in the controller's scope, so you have access to methods like `params`, `redirect_to` etc.
  - See [Prompt and Max Age](Prompt-and-Max-Age) for the full flow, including the `return_to` argument and error semantics.
- `select_account_for_resource_owner`
  - Defines how to trigger account selection to choose the current login user.
  - Required to support the `prompt=select_account` parameter.
  - The block is executed in the controller's scope, so you have access to methods like `params`, `redirect_to` etc.

The following settings are optional:

- `expiration`
  - Expiration time after which the ID Token must not be accepted for processing by clients.
  - The default is 120 seconds, it can be configured using a value or block.
    ```ruby
    # config/initializers/doorkeeper_openid_connect.rb
    Doorkeeper::OpenidConnect.configure do
      # ...
      expiration do |resource_owner, application|
        # You will have to ensure the application model implements an expiration method
        application.expiration
      end
      # ...
    end
    ```

- `protocol`
  - The protocol to use when generating URIs for the discovery endpoints.
  - The default is `https` for production, and `http` for all other environments
  - Note that the OIDC specification mandates HTTPS, so you shouldn't change this for production environments unless you have a really good reason!

- `end_session_endpoint`
  - The URL that the user is redirected to after ending the session on the client.
  - Used by implementations like https://github.com/IdentityModel/oidc-client-js.
  - The block is executed in the controller's scope, so you have access to your route helpers.
  - This setting only advertises the URL in the discovery document — the endpoint itself is implemented by your application. See [RP-Initiated Logout](RP-Initiated-Logout) for the full flow.

- `discovery_url_options`
  - The URL options for every available endpoint to use when generating the endpoint URL in the discovery response. Available endpoints: `authorization`, `token`, `revocation`, `introspection`, `userinfo`, `jwks`, `dynamic_client_registration`.
  - This option requires option keys with an available endpoint and [URL options](https://api.rubyonrails.org/v6.0.3.3/classes/ActionDispatch/Routing/UrlFor.html#method-i-url_for) as value.
  - The default is to use the request host, just like all the other URLs in the discovery response.
  - This is useful when you want endpoints to use a different URL than other requests. For example, if your Doorkeeper server is behind a firewall with other servers, you might want other servers to use an "internal" URL to communicate with Doorkeeper, but you want to present an "external" URL to end-users for authentication requests. Note that this setting does not actually change the URL that your Doorkeeper server responds on - that is outside the scope of Doorkeeper.

    ```ruby
    # config/initializers/doorkeeper_openid_connect.rb
    Doorkeeper::OpenidConnect.configure do
    # ...
      discovery_url_options do |request|
        {
          authorization: { host: 'host.example.com' },
          jwks:          { protocol: request.ssl? ? :https : :http }
        }
      end
    # ...
    end
    ```

- `apply_prompt_to_non_oidc_requests`
  - Whether to honor the `prompt` authorization parameter (`none`, `login`, `consent`, `select_account`) on plain OAuth requests that do not include the `openid` scope.
  - Defaults to `false`, which preserves the historical behavior of silently ignoring `prompt` outside of OIDC requests.
  - `max_age` enforcement remains OIDC-only regardless of this option, since it is defined by OIDC Core.

    ```ruby
    # config/initializers/doorkeeper_openid_connect.rb
    Doorkeeper::OpenidConnect.configure do
      # ...
      apply_prompt_to_non_oidc_requests true
      # ...
    end
    ```

- `dynamic_client_registration` / `authorize_dynamic_client_registration`
  - Enable (default: disabled) and optionally gate the client registration endpoint — see [Dynamic Client Registration](Dynamic-Client-Registration).

- `id_token_class` / `user_info_class` (2.0+)
  - Escape hatches to replace the objects that build the ID Token and the UserInfo response (`Doorkeeper::OpenidConnect::IdToken` and `Doorkeeper::OpenidConnect::UserInfo` by default). Pass the class name as a string.
  - The class name is resolved lazily at first use — zeitwerk-autoloaded classes in `app/` work — and the resolved class is not memoized, so code reloading in development picks up changes without a server restart.
  - **The configured class must inherit** from `Doorkeeper::OpenidConnect::IdToken` / `Doorkeeper::OpenidConnect::UserInfo` respectively; anything else raises `Errors::InvalidConfiguration` at first use. The base classes carry the security-critical behavior — required-claim enforcement ([OIDC Core §2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken)), the claim merge order that keeps the `claims` configuration block from overriding `sub` / `aud` / `exp`, and nonce and `at_hash` handling — so a subclass only overrides what it actually needs.

    ```ruby
    # config/initializers/doorkeeper_openid_connect.rb
    Doorkeeper::OpenidConnect.configure do
      # ...
      id_token_class "MyIdToken"
      user_info_class "MyUserInfo"
      # ...
    end
    ```

  - The usual override points are:

    | Method | Class | What it is for |
    | --- | --- | --- |
    | `claims` | both | Add or replace claims. Call `super.merge(...)` so the base claims are always present. A key that collides with a registered claim *does* replace it, so keep your keys distinct unless replacing it is what you mean — and on `UserInfo`, leave `sub` out of the merged hash unless replacing the canonical subject identifier is the intent. |
    | `audience` | `IdToken` | The `aud` claim. It defaults to the client's `uid`; per [OIDC Core §2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) it may be a string or an array. |
    | `select_key` | `IdToken` | Which key signs this particular token — see below. |

    ```ruby
    # app/models/my_id_token.rb
    class MyIdToken < Doorkeeper::OpenidConnect::IdToken
      def claims
        super.merge(tenant: access_token.application.tenant_id)
      end
    end
    ```

  - `select_key` (2.0+) returns the key this token is signed with, as an `IdToken::SigningKey` carrying the keypair, its `kid` and its algorithm together. Overriding it covers per-client keys, key rotation driven by your own schedule, and multi-tenant setups — cases where the key depends on the token being issued rather than on global configuration. The default implementation resolves `signing_key` / `signing_algorithm` once per token.

    ```ruby
    # app/models/my_id_token.rb
    class MyIdToken < Doorkeeper::OpenidConnect::IdToken
      def select_key
        tenant = access_token.application.tenant

        Doorkeeper::OpenidConnect::IdToken::SigningKey.new(
          keypair: OpenSSL::PKey::RSA.new(tenant.private_key_pem),
          kid: tenant.kid,
          algorithm: tenant.signing_algorithm, # e.g. "RS256"
        )
      end
    end
    ```

    Two things follow from returning the algorithm alongside the key. The `kid` is written into the ID Token's JOSE header, so clients can pick the right key out of a JWKS; and the `at_hash` digest of the `id_token token` response is derived from *this* algorithm rather than the global `signing_algorithm`, which is what [OIDC Core §3.2.2.10](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitTokenValidation) requires. The method is invoked exactly once per token, so an implementation that reads mutable state cannot make the signature and the `at_hash` disagree.

    > [!Warning]
    > Keys returned from `select_key` are **not** advertised automatically. The JWKS endpoint publishes what `signing_key` resolves to, so exposing any additional key — through your own JWKS handling, or by making `signing_key` return the full set — is the application's responsibility. Clients cannot validate a signature made with a key they never received.

- `open_id_request_class`
  - The model class used to store OpenID requests, `"Doorkeeper::OpenidConnect::Request"` by default.

## See also

- [Scopes](Scopes)
- [Claims](Claims)
- [Prompt and Max Age](Prompt-and-Max-Age)
- [Routes](Routes)
- [Nonces](Nonces)
- [RP-Initiated Logout](RP-Initiated-Logout)
- [Internationalization (I18n)](I18n)
- [Dynamic Client Registration](Dynamic-Client-Registration)
- [Troubleshooting](Troubleshooting)
