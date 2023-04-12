# Development Setup

## Installation
```sh
docker compose run --rm composer install
```

## Unit Tests 
```sh
docker compose run --rm phpunit
```

## Static Analysis
```sh
docker compose run --rm phpstan
```

## Code Format Checks
```sh
docker compose run --rm phpcs
```

## Code Coverage
```sh
docker compose run --rm phpunit-coverage
```