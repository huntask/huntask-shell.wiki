### NPM Scripts

You can run the docker containers by using preconfigured npm scripts:

| **Name**                 | **Description**                                     |
|--------------------------|-----------------------------------------------------|
| `docker:build`           | Builds the stack.                                   |
| `docker:build:debug`     | Builds the stack and include dev tools into images. |
| `docker:fullstack`       | Run all backend and frontend.                       |
| `docker:fullstack:tools` | Run all containers (backend, frontend, tools).      |
| `docker:identity:tools`  | Runs db, identity service and pgadmin.              |
| `docker:backend:tools`   | Runs db, identity + todolist service and pgadmin.   |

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

