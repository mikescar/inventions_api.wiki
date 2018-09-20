Development environment requires support for `docker-compose` version 2.

### Installation

To build initial containers: `docker-compose build`. Also run this after changing docker configs
(`Dockerfile`, `docker-compose.yml`).

Create a `docker/web.env` file containing these two `DATABASE_URL` values, and your other app secrets (the file is git-ignored):

```
BUNDLE_CONTRIBSYS_KEY=aaaaaaaaaaaaaaa
DATABASE_URL=postgres://postgres@db:5432/inventions-api
DATABASE_URL_TEST=postgres://postgres@db:5432/inventions-api_test
SECRET_KEY_BASE=bbbbbbbbbbbbbbbbbbbb
```

Then run:

```
docker-compose run web rails db:create
docker-compose run web rails db:migrate
docker-compose run web rails db:schema:load RAILS_ENV=test
```

### Local development

`docker-compose up` or `docker-compose up -d` if you want it to run in the background.

### Running Test Suite
`docker-compose run --rm web bundle exec rspec`, OR `docker exec -it inventions_api_web_1 bundle exec rspec` will execute in the already-running container. Or `docker exec -it inventions_api_web_1 spring rspec` if you wanna go fast.

### Heroku Deployment
## Heroku deployment
Create a heroku app, and after initial deployment plug your APP_NAME into:

```
heroku addons:create heroku-postgresql -a APP_NAME
heroku run rails secrets:setup -a APP_NAME
```

If you tell Heroku to use review apps, the `app.json` and `heroku.yml` included here will build/deploy to the review app automatically upon pushing a commit to any branch (`git push origin branch_name`)

To do this manually, once you're happy with the app & image:
```
heroku container:login
heroku container:push -a APP_NAME
heroku container:release -a APP_NAME
```

Or, rely on the circleci config here, and just do `heroku container:release -a APP_NAME` after a green build in circle.
