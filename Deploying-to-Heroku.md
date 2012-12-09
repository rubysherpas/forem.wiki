Forem [requires the environment to be initialized when precompiling assets](https://github.com/radar/forem/issues/320). By default, Heroku does not provide the configuration variables needed to initialize the environment. There are at least two workarounds for this:

1. Use Heroku's experimental [user-env-compile](https://devcenter.heroku.com/articles/labs-user-env-compile) feature.
2. [Compile assets locally](https://devcenter.heroku.com/articles/rails3x-asset-pipeline-cedar) before deploying.