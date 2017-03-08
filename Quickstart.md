After [installing](Installation) mu, you can initialize your mu.yml configuration file with:

```
mu init
```

To override the mu.yml config to match the port that your Dockerfile exposes, run:

```
mu init --port 80
```

To also initialize the environments, run:

```
mu init --env
```
