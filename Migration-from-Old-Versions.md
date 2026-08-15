# Migration from Old Versions

The intent of this document is to make migration of breaking changes as easy as possible. This page follows the same convention as the [core Doorkeeper gem](https://github.com/doorkeeper-gem/doorkeeper/wiki/Migration-from-old-versions).

Please also check the [CHANGELOG.md](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/blob/master/CHANGELOG.md) for a full list of changes before finalizing the upgrade process.

## From 1.10.x to 2.0.x

### Breaking changes:

- **`Doorkeeper::OpenidConnect::IdTokenToken` has been removed** ([#337](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/337), [#338](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/338))

  The hybrid `id_token token` response now builds its token from the configured `id_token_class` (`Doorkeeper::OpenidConnect::IdToken` by default) extended with `HybridIdTokenConcern`, instead of a dedicated `IdTokenToken` subclass. The `IdTokenToken` class no longer exists.

  **Who is affected?**

  - Code that subclasses `IdTokenToken` — subclass `IdToken` and include `HybridIdTokenConcern` instead:

    ```ruby
    # Before
    class MyIdTokenToken < Doorkeeper::OpenidConnect::IdTokenToken
    end

    # After
    class MyIdToken < Doorkeeper::OpenidConnect::IdToken
      include Doorkeeper::OpenidConnect::HybridIdTokenConcern
    end
    ```

  - Code that performs explicit type checks with `is_a?(IdTokenToken)` / `kind_of?(IdTokenToken)`. To detect whether an `IdToken` instance carries hybrid-flow behavior, check for the concern instead:

    ```ruby
    # Before
    token.is_a?(Doorkeeper::OpenidConnect::IdTokenToken)

    # After
    token.is_a?(Doorkeeper::OpenidConnect::IdToken) &&
      token.singleton_class.include?(Doorkeeper::OpenidConnect::HybridIdTokenConcern)
    ```

  Duck-typed usage is fully unaffected — the token object responds to the same methods and serializes identically on the wire.

- **Custom `id_token_class` must expose an `#access_token` reader** ([#337](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/337))

  The hybrid flow now builds the token object the same way regardless of whether you use the default `IdToken` or a custom `id_token_class`:

  ```ruby
  id_token_model.new(access_token, nonce).extend(HybridIdTokenConcern)
  ```

  `HybridIdTokenConcern` reads the access token via a public or private `#access_token` reader instead of accessing the `@access_token` instance variable directly. Its presence is validated at first use alongside the other required methods (`as_json`, `as_jws_token`, `issuer`).

  **Who is affected?**

  Only custom `id_token_class` implementations that do *not* inherit from `Doorkeeper::OpenidConnect::IdToken`. If your class inherits from `IdToken`, the reader is already defined on the base class and no change is needed.

- **Dynamic Client Registration: omitted `response_types` / `grant_types` now default per RFC 7591** ([#350](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/350))

  A registration request that omits `response_types` or `grant_types` now defaults to `["code"]` / `["authorization_code"]` per [RFC 7591 §2](https://www.rfc-editor.org/rfc/rfc7591#section-2), instead of echoing every type the server supports. Clients that relied on the old echo-everything behavior must now list the response/grant types they need explicitly in the registration request.

  Related DCR changes in the same release: the invented `invalid_client_params` error code has been replaced with RFC 7591 §3.2.2's `invalid_redirect_uri` / `invalid_client_metadata`, and the standard `implicit` grant type name is advertised and accepted instead of Doorkeeper's internal `implicit_oidc`.

### Other changes to be aware of:

- **New `id_token_class` / `user_info_class` escape hatches** ([#335](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/335), [#337](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/337))

  2.0 introduces the `id_token_class` and `user_info_class` options for advanced customization of the ID Token and UserInfo response objects — no released 1.10.x version had them. Configured class names are resolved lazily at first use rather than while the initializer loads, so zeitwerk-autoloaded classes in `app/` work, and the resolved class is not memoized, which means code reloading in development picks up changes without a server restart. The required-methods validation detects both public and private implementations. See [Configuration](Configuration) for the contract.

  **No action needed** on upgrade — these are new options.

- **New migration for RP-Initiated Logout `post_logout_redirect_uris`** ([#243](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/243))

  2.0 adds a nullable `post_logout_redirect_uris` column to `oauth_applications`. New installations get it from the regular install migration; existing installations should run:

  ```sh
  rails generate doorkeeper:openid_connect:add_post_logout_redirect_uris
  rails db:migrate
  ```

- **Hashed token secrets: the `id_token token` response and `at_hash` are corrected** ([#351](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/351), [#355](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/355))

  With Doorkeeper's `hash_token_secrets` enabled, the stored `token` attribute is a digest of the value the client actually receives. The `id_token token` implicit response returned that digest as its `access_token`, and the ID Token's `at_hash` claim was computed over it — so the client got an access token it could not use, and an `at_hash` that conforming client libraries reject. Both now use the plaintext token, the same way Doorkeeper's own `CodeResponse` / `TokenResponse` do.

  **Who is affected?** Deployments that enable `hash_token_secrets` *and* use `response_type=id_token token`. No action is needed beyond upgrading: nothing stored changes, and clients that worked around the mismatch by skipping `at_hash` validation keep working.

  In the same area, `#issued_token` is now defined on the OpenID Connect authorization responses, so `after_successful_authorization` hooks that read `context.issued_token` no longer raise `NoMethodError` for the `id_token` / `id_token token` response types.

- **The RFC 9207 `iss` authorization response parameter** ([#333](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/333))

  `id_token` / `id_token token` authorization responses — and OpenID Connect error redirects — now carry the `iss` parameter, and the discovery document advertises `authorization_response_iss_parameter_supported`. See the `issuer` notes in [Configuration](Configuration) for when this activates.

  **No action needed** on upgrade. The parameter is emitted only when Doorkeeper itself (6.0+) is configured with an `issuer`, so this is a no-op until you opt in.

- **Doorkeeper 6.0 is now allowed** ([#334](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/334))

  The gemspec dependency is now `>= 5.5, < 7.0`. When upgrading Doorkeeper itself to 6.0, note that its `force_pkce` option applies to confidential clients too, and does not exempt response types that never issue an authorization code — with `force_pkce` enabled, OpenID Connect `id_token` / `id_token token` authorization requests are rejected unless they carry a `code_challenge`.

## From 1.9.x to 1.10.x

### Breaking changes:

- **`expires_in` removed from pure `id_token` response** ([#254](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/254))
  
  When using the Implicit Flow with `response_type=id_token`, the response body and redirect URI no longer include the `expires_in` parameter.
  
  Per [OpenID Connect Core 1.0 §3.2.2.5](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitAuthResponse), `expires_in` represents the Access Token lifetime — but no access token is issued in a pure `id_token` response, so this value was always semantically incorrect.
  
  **Who is affected?**
  
  Only clients using `response_type=id_token`. The `response_type=id_token token` response is **not** affected — `expires_in` is still returned there alongside the access token.
  
  **What to do:**
  
  If your client was reading `expires_in` from a pure `id_token` response (e.g. to determine the ID Token’s lifetime), switch to the `exp` claim inside the ID Token itself, which is the authoritative expiration value per [OIDC Core §2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken).