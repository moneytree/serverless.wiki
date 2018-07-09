# Why

We added some of our CLI switches, such as `-p` for AWS publish, which are not available in the official Serverless.

# How to sync version

```sh
git remote add upstream git@github.com:serverless/serverless.git
git fetch upstream --tags
git checkout -b pr/update-serverless
git merge --no-ff v1.28.0 # or any version you want to ship
git push -u origin head
```

Open PR: https://github.com/moneytree/serverless/compare/master...moneytree:pr/update-serverless

Merge, then release with a new tag with `-mt` suffix:

https://github.com/moneytree/serverless/releases/new?tag=v[x.y.z]-mt
