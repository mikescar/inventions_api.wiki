`gem install bundler && bundle install`

### Development database creation

Set your `ENV['DATABASE_URL']` using format: `postgres://#{username}@#{hostname}:#{port}/#{database}`

`rails db:create && rails db:migrate && rails db:migrate RAILS_ENV=test`

### Running development environment

`rails server`

### Testing 

Just run `rspec`, or `rspec spec/models` or the like to run a subset of tests. To run only the tests
that failed last time, use `rspec --only-failures`.

### Heroku deployment
Create a heroku app, and after initial deployment plug your APP_NAME into:

```
heroku addons:create heroku-postgresql -a APP_NAME
heroku run rails secrets:setup -a APP_NAME
```

If you tell Heroku to use review apps, the `app.json` and `heroku.yml` included here will build/deploy to the review app automatically upon pushing a commit to any branch (`git push origin branch_name`)

### Local / Traditional
`git push heroku master`
