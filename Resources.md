### Service Endpoints

#### Proxy Resources

| **URL**                              | **Resource**             | **Purpose**                                    | **Comment**                                    | **User**          | **Password** | **Profiles**          |
|--------------------------------------|--------------------------|------------------------------------------------|------------------------------------------------|-------------------|--------------|-----------------------|
| `https://localhost`                  | Client                   | Under proxy when launched with docker compose. | -                                              | -                 | -            | `frontend`            |
| `https://localhost/identity`         | Identity Service         | User management                                | Docker compose, uses proxy                     | -                 | -            | `backend`, `identity` |
| `https://localhost/todolist`         | TodoList Service         | Todo management                                | Docker compose, uses proxy                     | -                 | -            | `backend`, `todolist` |
| `https://localhost/identity/swagger` | Identity Service Swagger | API playground                                 | Docker compose, uses proxy                     | -                 | -            | `backend`, `identity` |
| `https://localhost/todolist/swagger` | TodoList Service Swagger | API playground                                 | Docker compose, uses proxy                     | -                 | -            | `backend`, `todolist` |
| `https://localhost/pgadmin`          | PgAdmin                  | Database GUI                                   | Dev mode only                                  | `admin@admin.com` | `admin`      | `tools`               |

#### Local Resources

To run .NET services locally run `npm run docker:tools` (it will run db and pgadmin as docker containers) and then launch it in vscode.

![image](https://github.com/user-attachments/assets/5ddd3701-8792-4458-afaf-2929cf758da5)

| **URL**                              | **Resource**             | **Purpose**                                    | **Comment**                                    | **User**          | **Password** | **Profiles**          |
|--------------------------------------|--------------------------|------------------------------------------------|------------------------------------------------|-------------------|--------------|-----------------------|
| `http://localhost:4000`              | Client                   | Local launch.                                  | -                                              | -                 | -            |                       |
| `http://localhost:5050`              | PgAdmin                  | Database GUI                                   | Dev mode only                                  | `admin@admin.com` | `admin`      | `db`                  |
| `https://localhost:5432`             | PostgreSQL Server        | Main database                                  | -                                              | `postgres`        | `postgres`   | `tools`               |
| `http://localhost:8081`              | Identity Service         | User management                                | Local launch.                                  | -                 | -            | -                     |
| `http://localhost:8080`              | TodoList Service         | Todo management                                | Local launch.                                  | -                 | -            | -                     |
| `http://localhost:8081/identity/swagger`      | Identity Service Swagger | API playground                                 | Local launch.                                  | -                 | -            | -                     |
| `http://localhost:8080/todolist/swagger`      | TodoList Service Swagger | API playground                                 | Local launch.                                  | -                 | -            | -                     |

### Https

Https certificates are managed with **Caddy** reverse proxy. You can run `caddy:trust` to install caddy development certificates on windows. It will install caddy, do `caddy run` with our config and execute `caddy trust`.

#### Possible issues

Change powershell execution policy to run scripts:
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Install Chocolatey (windows package manager)
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('[https://community.chocolatey.org/install.ps1'))](https://community.chocolatey.org/install.ps1%27)))
```

### Generate dev certs manualy

 > ⚠️ This method is deprecated for current solution.

To avoid browser HTTPS warnings from the Swagger, generate and install `develpment.pfx` (password: `1111`) to Trusted Root Certification Authorities.
This enables trusted HTTPS in development (`ASPNETCORE_ENVIRONMENT=Development`).

```
dotnet dev-certs https --export-path certs/https/develpment.pfx --password 1111
dotnet dev-certs https --trust
```

To avoid browser HTTPS warnings from the client execute the following (for Windows):

```
mkcert -install
mkcert -key-file ./TodoList.Client/certs/nginx.key -cert-file ./TodoList.Client/certs/nginx.crt localhost
```