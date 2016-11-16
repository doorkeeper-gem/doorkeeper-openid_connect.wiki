# Enabling Standard Claims & Scopes for OpenId Connect  
OpenId Connect declares a few [Standard Claims](http://openid.net/specs/openid-connect-core-1_0.html#StandardClaims).  
OpenId Connect declares a few Scope values and their [corresponding Claims](http://openid.net/specs/openid-connect-core-1_0.html#ScopeClaims).  
To use these Standard Claims and scopes, you must enable the Scopes and define the Standard Claims.

# Enabling Scopes  
Scopes must be enabled in order to use them.  Scopes can be enabled in 2 places:  
1.  For each individual authorized app  
2.  For all apps using Doorkeeper  
  
## Enable Scope for an Individual App  
When authorizing the app (`POST /oauth/authorize`), add space separated scopes for each scope you would like included.  
Ex: `openid profile email`  
This is a more difficult way of enabling scopes and likely requires access to the database.  
  
## Enable Scope for All Apps using Doorkeeper  
In the Doorkeeper initializer, add config for your desired scopes
````
default_scopes :openid
optional_scopes :profile, :email, :address, :phone  
````
Note: Scopes set for an individual app will override all scopes set in the initializer.  
For example, if an individual app's scopes is `openid` only, it will not be able to access the `email` scope even though the initializer set it as an optional scope.  
  
# Defining Standard Claims  
Define standard claims in a `claims` block inside the `doorkeeper_openid_connect.rb` initializer.  You will need to assign values based upon your specific User model.  Here is a simple example for a few claims.  
  
````
claims do
  normal_claim :email do |resource_owner|
    resource_owner.email
  end

  normal_claim :name do |resource_owner|
    [resource_owner.first_name, resource_owner.last_name].join(' ')
  end
end
````