## Entities 

* Redirect
  * Path
  * URL 
  * Path Params (optional)
  * Tags (optional)

* User
  * Email

* Organization 
  * Subdomain

Users belong to many organizations.  

Redirects belong to one organization.  

Redirects belong to one user.  

Redirects are soft deleted.
Redirects are unique at the path,url for each organization.  

Organizations have rbac which control the behavior of actions for path, user, org. 

Organization roles.
* Admin - can change organization settings.
* User - can create and delete redirects 




## Routes
<organization>.hostname


`
/go/<path>/<path_action>  
/u/<user>/<user_action>  
/o/<org>/<org_action>  
/a/<app_path>  
/<single_chars_reserved>/
`