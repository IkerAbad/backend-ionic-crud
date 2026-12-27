# backend-ionic-crud

Servidor REST en Node.js con Express y MongoDB (mayo de 2023, ciclo de DAM) para la app [ionic-angular-crud-app](https://github.com/IkerAbad/ionic-angular-crud-app). Ofrece el CRUD de canciones (nombre y artista) con Mongoose.

## Rutas

Todas cuelgan de `/api`:

- `POST /create-song`: crea una canción.
- `GET /`: lista todas.
- `GET /get-song/:id`: devuelve una.
- `PUT /update-song/:id`: la modifica.
- `DELETE /delete-song/:id`: la borra.

La app también llama a `/login` y `/register`, que este servidor no implementa, así que el registro y el inicio de sesión de la app no funcionan contra él.

## Cómo arrancarlo

Necesita Node y un MongoDB local.

```
npm ci
node app.js
```

Escucha en el puerto 3000 y usa la base `mongodb://127.0.0.1:27017/node_db`. Se pueden cambiar con las variables de entorno `PORT` y `MONGO_URL`.

Las dependencias se instalan y los ficheros pasan la comprobación de sintaxis de `node`.

## Licencia

MIT, ver [LICENSE](LICENSE).

---

# backend-ionic-crud (English)

A REST server in Node.js with Express and MongoDB (May 2023, DAM vocational course) for the [ionic-angular-crud-app](https://github.com/IkerAbad/ionic-angular-crud-app) app. It offers a CRUD for songs (name and artist) with Mongoose.

## Routes

All under `/api`:

- `POST /create-song`: creates a song.
- `GET /`: lists them all.
- `GET /get-song/:id`: returns one.
- `PUT /update-song/:id`: updates it.
- `DELETE /delete-song/:id`: deletes it.

The app also calls `/login` and `/register`, which this server does not implement, so sign-up and login in the app do not work against it.

## Running it

It needs Node and a local MongoDB.

```
npm ci
node app.js
```

It listens on port 3000 and uses the database `mongodb://127.0.0.1:27017/node_db`. Both can be changed with the `PORT` and `MONGO_URL` environment variables.

The dependencies install and the files pass `node`'s syntax check.

## License

MIT, see [LICENSE](LICENSE).
