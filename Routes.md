# Routes

The installation generator will update your `config/routes.rb` to define all required routes:

``` ruby
Rails.application.routes.draw do
  use_doorkeeper_openid_connect
  # your routes
end
```

This will mount the following routes:

```
GET   /oauth/userinfo
POST  /oauth/userinfo
GET   /oauth/discovery/keys
GET   /.well-known/openid-configuration
GET   /.well-known/oauth-authorization-server
GET   /.well-known/webfinger
```

When [Dynamic Client Registration](Dynamic-Client-Registration) is enabled (`dynamic_client_registration true`), one additional route is mounted:

```
POST  /oauth/registration
```

> [!Note]
> On Doorkeeper 6.0+, `GET /.well-known/oauth-authorization-server` is answered by Doorkeeper's own RFC 8414 metadata route ([doorkeeper#1838](https://github.com/doorkeeper-gem/doorkeeper/pull/1838)), which takes precedence over the one this gem mounts at the same path (Rails matches the first route drawn, and `use_doorkeeper` comes before `use_doorkeeper_openid_connect` in the standard setup). Since [#353](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/353) (doorkeeper-openid_connect >= 2.0) the gem injects its OpenID Connect metadata (`jwks_uri`, `userinfo_endpoint`, signing algorithms, claims, …) into that document through Doorkeeper's `custom_metadata` seam, so the response stays consistent with `/.well-known/openid-configuration`. On Doorkeeper < 6.0 the gem's own route serves the path, as before.

With the exception of the hard-coded `/.well-known` paths (see [RFC 5785](https://tools.ietf.org/html/rfc5785)) you can customize routes in the same way as with Doorkeeper, please refer to [this page on their wiki](https://github.com/doorkeeper-gem/doorkeeper/wiki/Customizing-routes#version--05-1).

## Customizing the `jwks_uri` path in the discovery document

[`discovery_url_options`](Configuration) lets you tweak the host, protocol, or port of the published `jwks_uri`, but not the path itself. To advertise a custom path — while keeping `/oauth/discovery/keys` working for existing clients during a rollover — mount the discovery controller at the new path and re-point the `oauth_discovery_keys_url` helper at it via [`direct`](https://api.rubyonrails.org/classes/ActionDispatch/Routing/Mapper/CustomUrlHelpers.html#method-i-direct):

```ruby
# config/routes.rb
Rails.application.routes.draw do
  use_doorkeeper_openid_connect

  # 1. Mount the custom path under a non-conflicting helper name
  get "/-/jwks",
      to: "doorkeeper/openid_connect/discovery#keys",
      as: :custom_jwks

  # 2. Re-point oauth_discovery_keys_url at the new path
  direct(:oauth_discovery_keys) { |opts| custom_jwks_url(opts) }
end
```

After this, `.well-known/openid-configuration` returns `"jwks_uri": "https://example.com/-/jwks"`, and the original `/oauth/discovery/keys` route still responds (handy during a rollover).

> [!Note]
> A naive `match "/-/jwks", ..., as: :oauth_discovery_keys` won't work — Rails has refused to reuse a route name [since 4.0](https://github.com/rails/rails/commit/a2b7c0e69d) and raises `ArgumentError: Invalid route name, already in use: 'oauth_discovery_keys'`. The `direct` helper sidesteps this by overriding the URL helper itself rather than re-declaring the route name.

## Mounting under multiple namespaces (multiple resource owner models)

If your app authenticates more than one kind of resource owner (e.g. a `User` and a `Customer` Devise model) you may want to mount Doorkeeper — and this engine — more than once, each under its own namespace. Since [#320](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/320) (doorkeeper-openid_connect >= 2.0) this is supported out of the box: pass the enclosing scope's name to `use_doorkeeper_openid_connect` via `as:`:

```ruby
# config/routes.rb
Rails.application.routes.draw do
  scope :users, as: :users do
    use_doorkeeper { controllers authorizations: "users/authorizations" }
    use_doorkeeper_openid_connect as: :users
  end

  scope :customers, as: :customers do
    use_doorkeeper { controllers authorizations: "customers/authorizations" }
    use_doorkeeper_openid_connect as: :customers
  end
end
```

Rails already prefixes the route *helpers* of a named scope automatically (`users_oauth_authorization_url`, `customers_oauth_token_url`, …). The `as:` option — which must match the enclosing scope's `as:` — additionally tells the **discovery controller** which prefix to use when it resolves those helpers, so each mount's `/.well-known/openid-configuration` advertises its own endpoints (`/users/oauth/authorize`, `/customers/oauth/authorize`, …) instead of every discovery document pointing at the first mount's routes. A single un-scoped `use_doorkeeper_openid_connect` is unaffected — omitting `as:` preserves the plain `oauth_*` helpers.

The rest of the request flow is model-agnostic: the `resource_owner_authenticator` block can dispatch on whichever owner is signed in (`current_user || current_customer`), and claims / userinfo / ID token generation follow from whatever it returns.

> [!Note]
> All mounts share the same `issuer` by default. If each namespace should be a distinct OpenID Provider, configure [`issuer`](Configuration) with a callable — it can receive the request (e.g. `issuer ->(resource_owner, application, request) { ... }`) and derive the issuer from the request path.

### Older versions (before [#320](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/320))

On versions without first-class support, the discovery document is the one piece that needs attention: [`DiscoveryController#provider_response`](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/blob/v1.10.5/app/controllers/doorkeeper/openid_connect/discovery_controller.rb) (link pinned to v1.10.5 — the current implementation resolves helpers dynamically, so this subclassing approach only applies to pre-[#320](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/320) versions) builds the published endpoints by calling the un-prefixed route helpers (`oauth_authorization_url`, `oauth_token_url`, …) directly. The [`discovery_url_options`](Configuration) setting (added in [#126](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/issues/126)) lets you override the `host` / `protocol` / `port` of those URLs, but not *which* named helper is resolved — so under multiple mounts every namespace's discovery document points at the same set of endpoints.

The workaround is to subclass the discovery controller per namespace and re-point the helper calls at that namespace's routes:

```ruby
# app/controllers/users/discovery_controller.rb
module Users
  class DiscoveryController < Doorkeeper::OpenidConnect::DiscoveryController
    # This override must stay PUBLIC: `provider_response` guards the
    # introspection endpoint with `respond_to?(:oauth_introspect_url)`, which
    # only sees public methods. Overriding it in the private section below
    # doesn't raise — it silently drops `introspection_endpoint` from the
    # discovery document.
    def oauth_introspect_url(opts = {})
      users_oauth_introspect_url(opts)
    end

    private

    # Re-point each helper used by `provider_response` at the namespaced route.
    def oauth_authorization_url(opts = {})
      users_oauth_authorization_url(opts)
    end

    def oauth_token_url(opts = {})
      users_oauth_token_url(opts)
    end

    def oauth_revoke_url(opts = {})
      users_oauth_revoke_url(opts)
    end

    def oauth_userinfo_url(opts = {})
      users_oauth_userinfo_url(opts)
    end

    def oauth_discovery_keys_url(opts = {})
      users_oauth_discovery_keys_url(opts)
    end

    # ...and `oauth_dynamic_client_registration_url` (private is fine for
    # this one — it is called directly) if you advertise it.
  end
end
```

```ruby
# config/routes.rb (inside the `:users` scope, BEFORE `use_doorkeeper_openid_connect`)
get "/.well-known/openid-configuration",
    to: "users/discovery#provider", as: :users_openid_connect_config
```

Repeat for the `customers` namespace. Each `.well-known/openid-configuration` then advertises the endpoints for its own namespace.

> [!Warning]
> The order inside the scope matters: `use_doorkeeper_openid_connect` draws its own `GET /.well-known/openid-configuration`, and Rails dispatches to the first matching route. Placed after `use_doorkeeper_openid_connect`, your custom route never matches and the stock controller keeps answering — no error, just the un-namespaced document.

> [!Note]
> See [#192](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/issues/192) for the original discussion; first-class support was added in [#320](https://github.com/doorkeeper-gem/doorkeeper-openid_connect/pull/320).
