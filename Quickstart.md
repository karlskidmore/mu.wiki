<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="150">
<br/>

# Demo

Watch the 90 second demo below to see mu in action!

![Demo](https://github.com/stelligent/mu/wiki/quickstart/mu-quickstart.gif)

# Steps

* [Install](Installation) mu
* Create a new git repo and clone - `git clone git@github.com:my-github-user/my-app && cd my-app`
* Create a webpage - `vi index.html`

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
  </head>
  <body>Hello World!</body>
</html>
```

* Create Dockerfile - `vi Dockerfile`

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

* Initialize the `mu.yml` and `buildspec.yml` files: `mu init --port 80 --env`
* Update the `mu.yml` to use `/` for the `healthEndpoint`:

```yaml
service:
  name: extension
  port: 80
  healthEndpoint: /
  pathPatterns:
  - /*
  pipeline:

```

* Commit and push: `git add --all && git commit -m "mu init" && git push`
* Create the pipeline: `mu pipeline up`
* Enter your GitHub Token when prompted (creation of OAuth GitHub token guide [here](https://github.com/stelligent/devops-essentials/wiki/Prerequisites#create-an-oauth-token-in-github))
* Show the status of the service: `mu svc show`
* Once the `Acceptance Test` has Succeeded, go to the console URL and provide the manual approval of the production change
* Delete all resources in AWS: `mu purge`
