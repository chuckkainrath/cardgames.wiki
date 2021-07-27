All routes prefixed with /api

## User Auth
| Method   | Route   | Purpose               |
| -------------- | ----------- | --------------------- |
| POST           | /users/login | Login to the site |
| POST           | /users/sign-up |  Sign up to the site  |

## Game Routes
| Method | Route | Purpose |
| -------------- | ----------- | --------------------- |
| PATCH | /users/:user_id/ | Updates a users win/loss count |

## Leaderboard
| Method | Route | Purpose |
| -------------- | ----------- | --------------------- |
| GET | /users/leaderboard | Retrieves the top 10 winners |