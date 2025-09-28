# keystone-github-test

The project is for demostraton purposes only. It shows how a GitHub workflow is
able to "authenticate" to the Keystone-NG

## Keystone-NG

On the Keystone side an Identity Provider and the mapping must be created

```console
osc --os-cloud devstack-admin identity4 federation identity-provider create --name github --bound-issuer https://token.actions.githubusercontent.com --jwks-url https://token.actions.githubusercontent.com/.well-known/jwks

osc --os-cloud devstack-admin identity4 federation mapping create --idp-id <IDP_ID> --type jwt --domain-id <DOMAIN_ID> --token-user-id <USER_ID> --user-name-claim actor --user-id-claim actor_id --bound-subject repo:<REPO_NAME>:pull_request --bound-audiences github-jwt --bound-claims base_ref='"main"' --bound-claims workflow='"w1"' --name github
```

Such mapping will allow the workflow named "w1" from the pull request to branch
"main" to authenticate and get a working Keystone token.
