Deployment process using [Dokku](http://dokku.viewdocs.io/dokku/). Also, you can find some notes about dokku [here](https://gist.github.com/p1nox/dcfe68f6dc03b691b9b17bc60a736f99).


### Pre-requisites

- Ensure you have ssh access to api instance

```
Host fabtecuida_api_staging
  Hostname 52.91.182.173
  User ubuntu
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/id_rsa
  IdentitiesOnly yes
```

```
ssh fabtecuida_api_staging
```

### Procedure

```
# add dokku instance as a git remote
git remote add staging dokku@52.91.182.173:fabtecuida_api

# deploy
git push staging branch_you_want_to_deploy:master
```
