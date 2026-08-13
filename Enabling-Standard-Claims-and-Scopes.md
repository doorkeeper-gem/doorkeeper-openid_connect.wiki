# Enabling Standard Claims and Scopes

OpenID Connect defines a set of [Standard Claims](http://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) and the [scope values that request them](http://openid.net/specs/openid-connect-core-1_0.html#ScopeClaims) (`profile`, `email`, `address` and `phone`). To use them you need to do two things, each covered by its own page:

1. **Enable the scopes** — via `default_scopes` / `optional_scopes` in the Doorkeeper initializer, or per application. See [Scopes](Scopes).
2. **Define the claims** — in a `claims` block inside `config/initializers/doorkeeper_openid_connect.rb`. Standard Claims pick up their corresponding scope automatically. See [Claims](Claims).

This page previously duplicated that material; it now lives on the dedicated pages above, which stay in sync with the current configuration DSL.
