# RP-Initiated Logout

This gem supports the server side of [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) as follows: it advertises your logout endpoint in the discovery document, and it registers and validates per-client `post_logout_redirect_uris` ([client metadata](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#ClientMetadata), doorkeeper-openid_connect >= 2.0). The end-session endpoint itself is implemented by the host application — ending a session is inseparable from however your app manages sessions (Devise, custom cookies, …), so the gem stays out of that part.

## Advertising the endpoint

Configure `end_session_endpoint` with a block returning the URL of your logout endpoint. The block is executed in the controller's scope, so route helpers are available:

```ruby
# config/initializers/doorkeeper_openid_connect.rb
Doorkeeper::OpenidConnect.configure do
  # ...
  end_session_endpoint -> { oauth_logout_url }
end
```

The URL is published as the `end_session_endpoint` member of `/.well-known/openid-configuration`, which is where client libraries such as [oidc-client-js](https://github.com/IdentityModel/oidc-client-js) pick it up. When the setting is not configured, the member is omitted from the discovery document.

## Registering post-logout redirect URIs (doorkeeper-openid_connect >= 2.0)

Per [RP-Initiated Logout 1.0 §3](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#RedirectionAfterLogout), the OP must only redirect after logout to a `post_logout_redirect_uri` that the client registered beforehand. 2.0 stores these per client in a nullable `post_logout_redirect_uris` column on `oauth_applications` (newline-separated, like `redirect_uri`). New installations get the column from the regular install migration; existing installations add it with:

```sh
rails generate doorkeeper:openid_connect:add_post_logout_redirect_uris
rails db:migrate
```

On `Doorkeeper::Application` this provides:

- `post_logout_redirect_uris` — returns the registered URIs as an array (empty array when none are registered, or when the column hasn't been added yet).
- `post_logout_redirect_uris=` — accepts an array or a newline-separated string. Raises `ActiveModel::MissingAttributeError` with a pointer to the migration when the column is missing, so an assigned value can't be dropped silently.
- `valid_post_logout_redirect_uri?(uri)` — whether the given URI has been registered; this is the check your logout endpoint calls before redirecting.

Registered values are validated with exactly the same rules Doorkeeper applies to `redirect_uri` (forbidden schemes, fragments, relative URIs, `force_ssl_in_redirect_uri`, …), by delegating to Doorkeeper's own `RedirectUriValidator`. Registration is optional per the spec, so a blank value is allowed. [Dynamic Client Registration](Dynamic-Client-Registration) accepts and echoes `post_logout_redirect_uris`, rejecting invalid values with `invalid_client_metadata`.

## Implementing the end-session endpoint

The logout request arrives as a GET (or POST) with the parameters `id_token_hint`, `client_id`, `post_logout_redirect_uri` and `state` ([RP-Initiated Logout 1.0 §2](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#RPLogout)). All of them are optional, which is what makes this endpoint easy to get wrong: the rules the spec attaches to them are mostly about *not* acting on a request whose origin you cannot establish.

- **Identify the client from `id_token_hint`, and only from there.** `client_id` proves nothing — anyone can put a client ID in a URL — so the OP **MUST NOT** perform post-logout redirection when no `id_token_hint` is supplied, unless it has established the request's legitimacy by other means ([§3](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#RedirectionAfterLogout)).
- **When both are present, they must agree.** If `client_id` is sent alongside `id_token_hint`, the OP **MUST** verify that it identifies the client the ID Token was issued to ([§2](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#RPLogout)).
- **The hint must describe the session you are about to end.** If the supplied ID Token does not belong to the current OP session with the End-User, the OP **MUST** ask the End-User whether to proceed ([§2](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#RPLogout)).
- **Redirect only to a registered URI**, appending `state` when the client sent one, and fall back to a local page otherwise ([§3](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#RedirectionAfterLogout)).

Expired ID Tokens are still acceptable as hints; they were issued by this server, so they can be verified with the configured signing key.

```ruby
# config/routes.rb
get  "/oauth/logout",         to: "logouts#show",    as: :oauth_logout
post "/oauth/logout/confirm", to: "logouts#confirm", as: :confirm_oauth_logout
```

```ruby
# app/controllers/logouts_controller.rb
class LogoutsController < ApplicationController
  def show
    payload = id_token_hint_payload(params[:id_token_hint])
    application = payload && Doorkeeper.config.application_model.by_uid(payload["aud"])

    # §2: a client_id sent alongside the hint must identify the same client.
    if params[:client_id].present? && application && application.uid != params[:client_id]
      return head :bad_request
    end

    # §2: the hint must describe the session that is about to be ended.
    if application && current_user && payload["sub"] != subject_for(current_user, application)
      return head :bad_request
    end

    # §3 / §6: with no verifiable hint there is nothing to authenticate the
    # request, so neither log out nor redirect — ask the End-User instead.
    return render :confirm_logout unless application

    sign_out(current_user) if current_user # your session teardown here

    uri = params[:post_logout_redirect_uri]
    if application.valid_post_logout_redirect_uri?(uri)
      redirect_to with_state_param(uri, params[:state]), allow_other_host: true
    else
      # Never redirect to an unregistered URI (RP-Initiated Logout 1.0 §3).
      redirect_to root_url
    end
  end

  # Reached only from the confirmation page. There is still no verified client,
  # so this ends the session and stays local — it never redirects to a
  # post_logout_redirect_uri.
  def confirm
    sign_out(current_user) if current_user
    redirect_to root_url
  end

  private

  def id_token_hint_payload(hint)
    return if hint.blank?

    payload, = JWT.decode(
      hint,
      Doorkeeper::OpenidConnect.signing_key.keypair,
      true,
      algorithms: [Doorkeeper::OpenidConnect.signing_algorithm.to_s],
      verify_expiration: false, # expired ID Tokens remain valid as hints
    )
    payload
  rescue JWT::DecodeError
    nil
  end

  def subject_for(resource_owner, application)
    Doorkeeper::OpenidConnect.configuration.subject.call(resource_owner, application).to_s
  end

  def with_state_param(uri, state)
    return uri if state.blank?

    parsed = URI.parse(uri)
    parsed.query = [parsed.query, { state: state }.to_query].compact.join("&")
    parsed.to_s
  end
end
```

```erb
<%# app/views/logouts/confirm_logout.html.erb %>
<h1><%= t(".title", default: "Sign out?") %></h1>
<p>A site asked us to sign you out, but did not identify itself.</p>

<%# button_to emits the CSRF token; see the note on forgery protection below. %>
<%= button_to "Sign out", confirm_oauth_logout_path, method: :post %>
<%= link_to "Stay signed in", root_path %>
```

> [!Note]
> The verification example assumes a single asymmetric signing key. If you use [key rotation](Configuration) (`signing_key` as an array), try each entry of `Doorkeeper::OpenidConnect.signing_keys` in turn, so ID Tokens signed with a retired key are still accepted as hints during the rotation window.

> [!Warning]
> **Do not restore a `client_id` fallback.** Resolving the application from `client_id` when the hint is missing or fails to decode is the mistake this example exists to avoid: it lets an unauthenticated third party pick any registered client, and thereby any of that client's registered `post_logout_redirect_uris`, as the destination of a logout it initiated. §3 forbids post-logout redirection without an `id_token_hint` for exactly that reason, and §6 notes that logout requests carrying no valid hint are a denial-of-service vector against the End-User's session — which is why the unverified path above renders a confirmation page rather than signing anyone out.

> [!Note]
> A few details the example leaves implicit:
>
> - **`aud` may be an array.** The default `IdToken#audience` returns the client's `uid` as a string, so `by_uid(payload["aud"])` is correct out of the box. If a custom `id_token_class` overrides `audience` to return an array (which [OIDC Core §2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) allows), normalize it before the lookup and decide which entry identifies the initiating client.
> - **`sub` is whatever your `subject` configuration produced.** Comparing it against `current_user.id` works only for the default subject; with [pairwise subject identifiers](Configuration) the value is client-specific, which is why `subject_for` above re-derives it through the same configured block, for the same application.
> - **Forgery protection cuts both ways.** The confirmation form is a same-origin POST and must keep Rails' `protect_from_forgery` — without the CSRF token, an attacker could submit it on the End-User's behalf and re-create the very session teardown the confirmation exists to gate. The RP-initiated request itself is cross-origin, so if you also accept the POST form of the logout request per §2, that action needs `skip_before_action :verify_authenticity_token` scoped to it alone — never controller-wide.
> - **Open registration widens the blast radius.** With `dynamic_client_registration` enabled and no `authorize_dynamic_client_registration` configured, anyone can register a client and its `post_logout_redirect_uris`. Registration alone still cannot direct a logout anywhere — the redirect requires an `id_token_hint` this server signed for that client — but it does mean the set of registered destinations is not one you curate. See [Dynamic Client Registration](Dynamic-Client-Registration#authorization).

## See also

- [Configuration](Configuration) — `end_session_endpoint` and the other initializer settings
- [Dynamic Client Registration](Dynamic-Client-Registration) — registering `post_logout_redirect_uris` dynamically
- [Migration from Old Versions](Migration-from-Old-Versions) — adding the `post_logout_redirect_uris` column to an existing installation
