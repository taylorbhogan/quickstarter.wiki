# API Documentation

Team1's API is organized around ReST. Our API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

These API routes are not user-facing and should only be used by developers.

## Session Routes

#### `GET /api/auth`

Returns the user object if the user ID stored in the session is valid. Otherwise, it returns a 401 with a message of "Unauthorized."

#### `POST /api/auth/login`

Returns the user object if the user provided credentials that match a user in the database.

#### `GET /api/auth/logout`

Returns a message of `"User logged out"` on successful logout.

#### `POST /api/auth/signup`

Returns the new user object if the user provided all the required information to create a new user account.

## Project Routes

## Search Routes

