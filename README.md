# todo-app

Basic Rails 8 bootstrap application using PostgreSQL and `mise`.

## Requirements

- PostgreSQL
- `mise`

## Setup

```sh
mise install
bundle install
bin/rails db:prepare
```

## Run

```sh
bin/dev
```

## Test and lint

```sh
bin/rails test
bin/rubocop
```
