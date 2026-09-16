# Migration from Old Versions

The intent of this document is to make migration of breaking changes as easy as possible. This page follows the same convention as the [core Doorkeeper gem](https://github.com/doorkeeper-gem/doorkeeper/wiki/Migration-from-old-versions).

Please also check the [CHANGELOG.md](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/blob/master/CHANGELOG.md) for a full list of changes before finalizing the upgrade process.

## From 1.10.x to 2.0.x

### Breaking changes:

- **`Doorkeeper::OpenidConnect::IdTokenToken` has been removed** ([#337](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/337), [#338](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/338))

  The `id_token token` response now builds its token from the configured `id_token_class` (`Doorkeeper::OpenidConnect::IdToken` by default) extended with `AtHashConcern`, instead of a dedicated `IdTokenToken` subclass. The `IdTokenToken` class no longer exists.

  **Who is affected?**

  - Code that subclasses `IdTokenToken` — subclass `IdToken` and include `AtHashConcern` instead:

    ```ruby
    # Before
    class MyIdTokenToken < Doorkeeper::OpenidConnect::IdTokenToken
    end

    # After
    class MyIdToken < Doorkeeper::OpenidConnect::IdToken
      include Doorkeeper::OpenidConnect::AtHashConcern
    end
    ```

  - Code that performs explicit type checks with `is_a?(IdTokenToken)` / `kind_of?(IdTokenToken)`. To detect whether an `IdToken` instance carries the `at_hash` behavior, check for the concern instead:

    ```ruby
    # Before
    token.is_a?(Doorkeeper::OpenidConnect::IdTokenToken)

    # After
    token.is_a?(Doorkeeper::OpenidConnect::IdToken) &&
      token.singleton_class.include?(Doorkeeper::OpenidConnect::AtHashConcern)
    ```

  Duck-typed usage is fully unaffected — the token object responds to the same methods and serializes identically on the wire.

- **`HybridIdTokenConcern` has been renamed to `AtHashConcern`** ([#399](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/399))

  The old name described `response_type=id_token token` as a hybrid flow, but [OpenID Connect Core 1.0 §3.2](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitFlowAuth) defines that response type under the **Implicit Flow**; the Hybrid Flow response types of [§3.3](https://openid.net/specs/openid-connect-core-1_0.html#HybridFlowAuth) (`code id_token`, `code token`, `code id_token token`) are not implemented by this gem. What the concern actually does is add the `at_hash` claim, which is what the new name says.

  ```ruby
  # Before (2.0.0.beta1)
  include Doorkeeper::OpenidConnect::HybridIdTokenConcern

  # After (2.0.0)
  include Doorkeeper::OpenidConnect::AtHashConcern
  ```

  **Who is affected?**

  Only code written against `2.0.0.beta1`, which is the single release that ever shipped the old constant. It was therefore removed **without an alias** — `Doorkeeper::OpenidConnect::HybridIdTokenConcern` now raises `NameError`. Nothing in 1.10.x or earlier referenced it.

- **`id_token_class` / `user_info_class` must inherit from the base classes** ([#364](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/364), [#344](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/issues/344))

  A configured `id_token_class` must be a subclass of `Doorkeeper::OpenidConnect::IdToken`, and `user_info_class` a subclass of `Doorkeeper::OpenidConnect::UserInfo`. Anything else raises `Doorkeeper::OpenidConnect::Errors::InvalidConfiguration` at first use:

  ```
  The configured id_token_class (MyIdToken) must inherit from Doorkeeper::OpenidConnect::IdToken
  ```

  This replaces the duck-typing check of `2.0.0.beta1`, which only verified that the class responded to `as_json`, `as_jws_token`, `issuer` and `access_token`. Method presence proved too weak a guarantee — ActiveSupport defines `as_json` on `Object`, so almost any class passed — while it also said nothing about the security-critical behavior a from-scratch implementation has to reproduce: required-claim enforcement, the merge order that keeps the `claims` configuration block from overriding `sub` / `aud` / `exp`, and nonce and `at_hash` handling. Inheriting carries all of it, so a subclass only overrides what it actually needs.

  **Who is affected?**

  Only code written against `2.0.0.beta1` (no released 1.10.x version had these options). A class that already inherits needs no change; a standalone implementation becomes:

  ```ruby
  # Before (2.0.0.beta1) — a standalone class satisfying the method list
  class MyIdToken
    attr_reader :access_token

    def initialize(access_token, nonce = nil, expires_in = nil)
      # ... reimplements everything the base class does
    end

    def as_json(*)
      # ...
    end

    def as_jws_token
      # ...
    end

    def issuer
      # ...
    end
  end

  # After (2.0.0) — inherit, and override only what differs
  class MyIdToken < Doorkeeper::OpenidConnect::IdToken
    def claims
      super.merge(tenant: access_token.application.tenant_id)
    end
  end
  ```

  This also subsumes the beta1 requirement that a custom `id_token_class` expose an `#access_token` reader ([#337](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/337)) — the base class defines it.

  **New in the same change: `IdToken#select_key`.** Requiring inheritance means the cases that used to justify a from-scratch class need narrower seams instead, and key selection is one of them — replacing `as_jws_token` just to sign with a different key would also detach the `at_hash` digest from the algorithm the token is actually signed with. `select_key` returns an `IdToken::SigningKey` — the key material, its `kid` and its algorithm kept together — and the `at_hash` digest follows the algorithm of the key actually used, as [OIDC Core §3.2.2.10](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitTokenValidation) requires, instead of the globally configured `signing_algorithm`. See [Configuration](Configuration) for the contract and an example.

- **`jws_private_key` and `jws_public_key` have been removed** ([#387](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/387))

  Both were long-deprecated aliases kept alive on the configuration builder: `jws_private_key` was renamed to `signing_key` in v1.2.0 (it forwarded to it while printing a deprecation warning), and `jws_public_key` was found to be unused and deprecated in v1.1.1 (it did nothing at all). Neither method exists any more, so an initializer still calling one raises `NoMethodError` at boot.

  **What to do:**

  ```ruby
  # Before
  Doorkeeper::OpenidConnect.configure do
    jws_private_key File.read("config/keys/private.pem")
    jws_public_key File.read("config/keys/public.pem")
  end

  # After
  Doorkeeper::OpenidConnect.configure do
    signing_key File.read("config/keys/private.pem")
    # jws_public_key has no replacement — the public key is derived from
    # signing_key and published through the JWKS endpoint.
  end
  ```

- **Dynamic Client Registration: omitted `response_types` / `grant_types` now default per RFC 7591** ([#350](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/350))

  A registration request that omits `response_types` or `grant_types` now defaults to `["code"]` / `["authorization_code"]` per [RFC 7591 §2](https://www.rfc-editor.org/rfc/rfc7591#section-2), instead of echoing every type the server supports. Clients that relied on the old echo-everything behavior must now list the response/grant types they need explicitly in the registration request.

  Related DCR changes in the same release: the invented `invalid_client_params` error code has been replaced with RFC 7591 §3.2.2's `invalid_redirect_uri` / `invalid_client_metadata`, and the standard `implicit` grant type name is advertised and accepted instead of Doorkeeper's internal `implicit_oidc`.

### Other changes to be aware of:

- **New `id_token_class` / `user_info_class` escape hatches** ([#335](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/335), [#337](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/337))

  2.0 introduces the `id_token_class` and `user_info_class` options for advanced customization of the ID Token and UserInfo response objects — no released 1.10.x version had them. Configured class names are resolved lazily at first use rather than while the initializer loads, so zeitwerk-autoloaded classes in `app/` work, and the resolved class is not memoized, which means code reloading in development picks up changes without a server restart (only the validation result is cached, keyed on the resolved class, so a reloaded class is re-validated). The configured class must inherit from `Doorkeeper::OpenidConnect::IdToken` / `UserInfo` — see the breaking change above — and typically overrides only `claims`, `audience` or `select_key`. See [Configuration](Configuration) for the contract.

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

- **Dynamic Client Registration: an omitted `scope` now falls back to `default_scopes`** (2.0.0)

  A registration request without `scope` used to persist an empty scope set. Since 2.0.0 the client is registered with the server's `default_scopes` instead, matching what a request for those scopes would have produced.

  **Who is affected?** Deployments that enable `dynamic_client_registration`. Existing registrations are not rewritten on upgrade; review any `oauth_applications` row whose `scopes` is blank and set it to the scopes that client should have.

## From 1.9.x to 1.10.x

### Breaking changes:

- **Arity-2 `issuer` blocks receive different arguments** ([#298](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/issues/298), [#299](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/299))

  In 1.9.0 the discovery endpoint passed `request` as the first argument to a two-argument `issuer` block, while the ID Token path passed `(resource_owner, application)` — the same block received different things depending on who called it. Since 1.10.0 an arity-2 block always receives `(resource_owner, application)`, which are both `nil` in the discovery context.

  **Who is affected?**

  Configurations whose `issuer` block takes exactly two arguments and derives the issuer from the first one, expecting the request:

  ```ruby
  # Before — the first argument was `request` in the discovery context only
  issuer do |request, _application|
    request.base_url
  end
  ```

  On 1.10.0 that block returns `nil` for discovery, which was advertised as an empty `issuer` that no longer matched the `iss` claim of issued ID Tokens. Since 1.10.1 the same situation raises `Errors::InvalidConfiguration` instead of publishing a non-conformant document.

  **What to do:**

  Migrate to the arity-3 form, which is explicit about all three contexts:

  ```ruby
  # After
  issuer do |_resource_owner, _application, request|
    request&.base_url || "https://default.example.com"
  end
  ```

  Blocks with arity 0 or 1, and plain string values, are unaffected. See [Configuration](Configuration) for the full dispatch rules.

- **Dynamically registered clients are now confidential by default** ([#263](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/263), [GHSA-m6vc-f87m-cc2h](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/security/advisories/GHSA-m6vc-f87m-cc2h))

  In 1.9.0, [Dynamic Client Registration](Dynamic-Client-Registration) created every client as public (`confidential: false`) even while issuing it a `client_secret`. Since 1.10.0 the flag is derived from `token_endpoint_auth_method` per RFC 7591: the default `client_secret_basic` registers a confidential client, `none` registers a public one, and unsupported values are rejected with `invalid_client_metadata`.

  **Who is affected?**

  Anyone who enabled `dynamic_client_registration` on 1.9.0. Two things change:

  - New registrations that omit `token_endpoint_auth_method` now produce confidential clients, which must authenticate at the token endpoint with their `client_secret`. A client that relied on being treated as public has to send its secret, or register with `token_endpoint_auth_method: "none"`.
  - **Clients registered on 1.9.0 keep their stored `confidential: false`** — the upgrade does not rewrite existing rows. Audit them and flip the ones that were issued a `client_secret`:

    ```ruby
    Doorkeeper.config.application_model
              .where(confidential: false)
              .where.not(secret: [nil, ""])
    ```

- **`expires_in` removed from pure `id_token` response** ([#254](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/254))
  
  When using the Implicit Flow with `response_type=id_token`, the response body and redirect URI no longer include the `expires_in` parameter.
  
  Per [OpenID Connect Core 1.0 §3.2.2.5](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitAuthResponse), `expires_in` represents the Access Token lifetime — but no access token is issued in a pure `id_token` response, so this value was always semantically incorrect.
  
  **Who is affected?**
  
  Only clients using `response_type=id_token`. The `response_type=id_token token` response is **not** affected — `expires_in` is still returned there alongside the access token.
  
  **What to do:**
  
  If your client was reading `expires_in` from a pure `id_token` response (e.g. to determine the ID Token’s lifetime), switch to the `exp` claim inside the ID Token itself, which is the authoritative expiration value per [OIDC Core §2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken).