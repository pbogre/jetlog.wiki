### Docker (recommended)

Use the sample `docker-compose.yml` from the repo or make your own. 
Make sure to add a volume from your data path to `/data`, and remember that the application in the container runs on port `3000`.

**Note**: Please make sure that the volume you are binding to the container has appropriate ownership, otherwise it won't start. 
To do this, you can either create the folder to be used as volume before running the container for the first time, or let docker 
create it first and then set its ownership manually by running `sudo chown -R 1000:1000 /path/to/volume/folder` (you can change
`1000:1000` to whatever your user and group IDs are).

**Non-stable releases**: You can pull the image with the `:experimental` tag to gain access to the latest features which have not been thoroughly tested yet.

**Supported platforms**: `linux/amd64`, `linux/arm64`. 

Below are some of the environment variables you can set in the Docker Compose.

| Name          | Default | Function            |
|---------------|---------|---------------------|
| `APP_PATH`    | `/app`  | App path            |
| `DATA_PATH`   | `/data` | Data path           |
| `PGID`        | `1000`  | Group ID for Jetlog |
| `PUID`        | `1000`  | User ID for Jetlog  |
| `JETLOG_PORT` | `3000`  | HTTP Port           |

### Manual (development)

1. Clone the repository and `cd` to it
2. Install npm dependencies and build frontend
    ```
    npm ci
    npm run build
    ```
3. Install pipfile dependencies with pipenv
    ```
    pip install pipenv
    pipenv install
    ```
4. Open the virtual shell and start the server
    ```
    pipenv shell
    (jetlog) python -m uvicorn main:app --app-dir server --host 0.0.0.0 --port 3000
    ```
5. All done, you can open `http://localhost:3000` on your browser to view jetlog