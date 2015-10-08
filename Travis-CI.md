# Travis

Travis is used for Continue Integration.

## Configuration

### Database

The Heroku database is used by Travis.
It requires SSL configuration: the `sslmode=require` must be add to URL parameters.

See system variable `DATABASE_URL_PARAMETERS`.