# SeasonsKing API

![Server](https://img.shields.io/badge/Server-2da44e?style=flat-square)
![No longer maintained](https://img.shields.io/badge/No_longer_maintained-6e7781?style=flat-square)
![2020](https://img.shields.io/badge/2020-6e7781?style=flat-square)

The REST API of SeasonsKing, a TV series tracker. It handles user accounts, series lookups and the series each user follows.

> [!NOTE]
> This project is no longer maintained. The last commit is from October 2020.

## What it does

- Registers users and authenticates them, returning a JSON Web Token.
- Lets a user change their preferred language.
- Searches series and gets a series by id from TheTVDB.
- Lets a user follow a series and store whether it is a favourite, a rating, whether to notify, and whether it was seen and finished.
- Lists, updates and removes those follows.

## How it was built

| Layer | Choice |
| --- | --- |
| Server | Node.js, Express 4 |
| Database | MongoDB with Mongoose |
| Auth | `bcrypt` password hashes and JSON Web Tokens |
| Series data | TheTVDB API v3 through a small client in `app/lib/tvdb-node.js` |
| Other | `helmet`, `morgan` request logging |

Registration and login are public routes. Every other route goes through a token check first, so the follows and series routes only work for signed-in users.

```
server.js        Express app and route wiring
app/routes/      users, follows, series routes
app/api/         controllers and Mongoose models
app/handlers/    token check and error handlers
app/lib/         TheTVDB client
config/          database connection
```

## Run it locally

You need a running MongoDB instance. Set these environment variables before starting: `MONGODB_URI`, `JWT_SECRET` and `TVDB_API_KEY`.

```bash
npm install
node server.js
```

The server listens on http://localhost:3000.

## Related

- [seasons-app](https://github.com/jonathanfernandezfm/seasons-app): the Expo mobile app for this API.
- [tfg-front-end](https://github.com/jonathanfernandezfm/tfg-front-end) and [tfg-back-end](https://github.com/jonathanfernandezfm/tfg-back-end): a later take on the same idea, from 2021.
