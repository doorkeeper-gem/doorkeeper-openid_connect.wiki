# Dynamic Client Registration

This gem supports [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html) based on [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591).

To enable dynamic client registration, add the following to `config/initializers/doorkeeper_openid_connect.rb`:

```ruby
Doorkeeper::OpenidConnect.configure do
  # ...
  dynamic_client_registration true
  # ...
end
```

This exposes a `POST /oauth/registration` endpoint where OAuth clients can register themselves.

## Supported parameters

The registration endpoint currently accepts the following client metadata parameters, from [RFC 7591 §2](https://www.rfc-editor.org/rfc/rfc7591#section-2) and [OpenID Connect RP-Initiated Logout 1.0 §2](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#ClientMetadata):

| Parameter | Description |
| --- | --- |
| `client_name` | Human-readable name of the client |
| `redirect_uris` | Array of redirection URIs |
| `scope` | Space-delimited list of requested scopes. Validated against the server's configured scopes (`default_scopes` + `optional_scopes`, v1.10.4+): unsupported scopes are silently dropped and the confirmed set is echoed in the response; a request whose scopes are *all* unsupported is rejected with `invalid_client_metadata`. Since 2.0, a request that omits `scope` registers the client with the server's `default_scopes`; earlier versions stored an empty scope set. |
| `token_endpoint_auth_method` | Requested authentication method. Defaults to `client_secret_basic`. `none` is always allowed (and registers a public client); other allowed values come from Doorkeeper's client authentication methods registry on Doorkeeper 6.0+ ([doorkeeper#1840](https://github.com/doorkeeper-gem/doorkeeper/pull/1840)), or from the legacy `client_credentials_methods` configuration on older versions. Unsupported values are rejected with `invalid_client_metadata`. |
| `application_type` | Client type: `web` (default) or `native`, per [OpenID Connect Dynamic Client Registration 1.0 §2](https://openid.net/specs/openid-connect-registration-1_0.html#ClientMetadata). Unsupported values are rejected with `invalid_client_metadata`. |
| `response_types` | Array of OAuth 2.0 response types the client will use. Must be a subset of the server's supported response types. Since 2.0, defaults to `["code"]` when omitted, per [RFC 7591 §2](https://www.rfc-editor.org/rfc/rfc7591#section-2) (older versions defaulted to the server's full set). |
| `grant_types` | Array of OAuth 2.0 grant types the client will use. Must be a subset of the server's supported grant types. Since 2.0, defaults to `["authorization_code"]` when omitted, per [RFC 7591 §2](https://www.rfc-editor.org/rfc/rfc7591#section-2) (older versions defaulted to the server's full set). |
| `post_logout_redirect_uris` | Array of post-logout redirection URIs for [RP-Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#ClientMetadata) (2.0+). Accepted only when the `oauth_applications` table has the `post_logout_redirect_uris` column (see the [migration guide](Migration-from-Old-Versions#from-110x-to-20x)) and echoed back in the response when present (an omitted or empty value is absent from the response); the URIs are validated by the same rules as `redirect_uri`, and invalid values are rejected with `invalid_client_metadata`. |

When `token_endpoint_auth_method` is set to `none`, the client is registered as **public** (i.e. `confidential: false`). For all other values — or when the parameter is omitted — the client is registered as **confidential**, matching the RFC 7591 default of `client_secret_basic`. Registrations made before v1.10.0 predate this rule and were all stored as public; see the [migration guide](Migration-from-Old-Versions#from-19x-to-110x) if you enabled the endpoint on 1.9.0.

Registered clients are created through Doorkeeper's configured `application_class` (2.0+; earlier versions instantiated `Doorkeeper::Application` directly), so a custom application model receives its own callbacks and validations here just as it does everywhere else.

A successful registration answers `201 Created` with the issued credentials — `client_id`, `client_id_issued_at`, and, for confidential clients, `client_secret` with `client_secret_expires_at: 0` (never expires, RFC 7591 §3.2.1, v1.10.2+) — plus the confirmed `client_name`, `redirect_uris`, `token_endpoint_auth_method` (and the server's `token_endpoint_auth_methods_supported`), `response_types`, `grant_types`, `scope`, `application_type`, and, when present, `post_logout_redirect_uris`. `client_name` is echoed since 2.0 ([#381](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/381)), as [RFC 7591 §3.2.1](https://www.rfc-editor.org/rfc/rfc7591#section-3.2.1) requires of all registered metadata; earlier versions stored it but left it out of the response. It is always present in the response, since the application model validates the name. While registration is enabled the endpoint is also advertised as `registration_endpoint` in the discovery document.

Other RFC 7591 parameters (e.g. `client_uri`, `logo_uri`, `contacts`) require schema additions to `oauth_applications` and are not yet supported.

## Authorization

By default, the registration endpoint is open to any request. To require authorization (e.g. an Initial Access Token per [RFC 7591 §3.1](https://www.rfc-editor.org/rfc/rfc7591#section-3.1)), configure `authorize_dynamic_client_registration`:

```ruby
Doorkeeper::OpenidConnect.configure do
  # ...
  dynamic_client_registration true
  authorize_dynamic_client_registration do
    # Fail closed when the token isn't configured, so an unset env var can't
    # leave the endpoint open. Compare in constant time to avoid leaking the
    # token via timing; digesting first keeps the comparison fixed-length so
    # the token's length isn't leaked either.
    expected = ENV["DCR_INITIAL_ACCESS_TOKEN"].to_s
    next false if expected.empty?

    provided = request.headers["Authorization"].to_s
    ActiveSupport::SecurityUtils.secure_compare(
      Digest::SHA256.hexdigest(provided),
      Digest::SHA256.hexdigest("Bearer #{expected}"),
    )
  end
  # ...
end
```

The block is evaluated in the controller scope (with access to `request`, `params`, `request.headers`, etc.). Return a truthy value to allow the request, or a falsy value to reject it with `401 invalid_token`.

When not configured (default), the endpoint remains open for backward compatibility.
