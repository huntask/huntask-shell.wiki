## PgAdmin

You can view and manage your databse from pgadmin. When you run docker you can view it by visiting `http://localhost:5050`. Then you should enter admin credentials (by default `admin@admin.com` / `admin`).

Then you can add a new server:

<img width="937" alt="image" src="https://github.com/user-attachments/assets/40b016c4-459c-4c8d-80c0-c6583396c9b9" />

Specify name:

![image](https://github.com/user-attachments/assets/1afd091f-7545-493a-9da1-8ebcbf98481b)

Then specify connection details. The `name` and `password` should be set to `postgres` by default for PostgreSQL. The host should be `db` as we run it in the docker compose service with this name.

![image](https://github.com/user-attachments/assets/3ca9bceb-aeec-47e8-80c7-712eabfaf851)
