A complete installation guide on UUIDs as primary keys with Doorkeeper can be found at the [Doorkeeper wiki](https://github.com/doorkeeper-gem/doorkeeper/wiki/Using-PostgreSQL-UUIDs-as-primary-keys-with-Doorkeeper).  
  
To enable UUID for OpenID Connect, simply adjust the generated migration:  
  
```diff
---    create_table :oauth_openid_requests do |t|
---      t.integer :access_grant_id, null: false

+++    create_table :oauth_openid_requests, id: :uuid do |t|
+++      t.uuid :access_grant_id, null: false
      t.string :nonce, null: false
    end
```