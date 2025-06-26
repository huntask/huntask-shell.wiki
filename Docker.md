### NPM Scripts

You can run the docker containers by using preconfigured npm scripts:

| **Name**             | **Description**                                         |
|----------------------|---------------------------------------------------------|
| `docker:build`       | Builds the stack.                                       |
| `docker:build:debug` | Builds the stack and include dev tools into images.     |
| `docker:run:db`      | Run only db and pgadmin (useful for local development). |
| `docker:run`         | Run all backend and frontend (Proxy and DB included).   |
| `docker:run:detach`  | Same as `docker:run` but in detached mode.              |

### Docker compose

You can build and run docker compose manually:
```sh
docker compose -f docker-compose.yml up --build
```
If you want to include `vsdbg` add `docker-compose.debug.yml` oveerride:
```sh
docker compose -f docker-compose.yml -f docker-compose.debug.yml up --build
```
Or run specifying necessary profiles:
```sh
docker compose -f docker-compose.yml up --profile tools --profile backend --profile frontend --build
```

