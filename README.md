# Smartsheet Weekly Reporter

Fetch tasks from Smartsheet for the specified user and week, via a Streamlit web app that runs in your browser.

## Prerequisites

- OS: Ubuntu Linux
- Python: 3.12+

## Install Python Packages

Create a virtual environment and activate it:
```bash
python3 -m venv venv
source venv/bin/activate
```

Use `pip` to install the required packages:
```bash
pip install -e ".[dev]"
```

## Environmental Variables Setup

Create a file named `.env` in the root directory of the project:

```dotenv
API_TOKEN=your_smartsheet_api_token
SHEET_ID=your_smartsheet_id
```

## Usage

Get the streamlit running in minutes:

```bash
streamlit run main.py
```

---

## Deployment

This app is deployed on an Ubuntu VM. The Streamlit app runs inside a Docker container, managed by Docker Compose. Nginx on the host acts as a reverse proxy to serve the application.

**Environment Variables**

The container mounts the `.env` file from the repository folder instead of copying it into the image, so create it on the server first (see [Environmental Variables Setup](#environmental-variables-setup)). It holds the Smartsheet API token and is not tracked by git.

**Docker Setup**

The container settings (port, `.env` mount, restart policy) are defined in [docker-compose.yml](docker-compose.yml). From the repository folder, build and start the container:

```bash
docker compose up -d --build
```

Run the same command after `git pull` to deploy a new version; it rebuilds the image and replaces the container.

Confirm the container:

```bash
docker compose ps
docker compose logs
```

**Nginx Configuration**

This app's Nginx routing is defined in [deploy/nginx/smartsheet-weekly-reporter.conf](deploy/nginx/smartsheet-weekly-reporter.conf). It contains only this app's `location` block, so other apps on the same server can keep their own.

Copy it to the Nginx snippets folder:

```bash
sudo cp deploy/nginx/smartsheet-weekly-reporter.conf /etc/nginx/snippets/
```

`/etc/nginx/sites-available/apps` is shared by every app on the server. Add the `include` line inside its `server` block and leave the other apps' entries as they are:

```nginx
server {
    listen 80;
    server_name localhost;

    client_max_body_size 50M;

    include snippets/smartsheet-weekly-reporter.conf;

    # Other apps' location blocks or include lines stay here.

    location / {
        return 404;
    }
}
```

Then enable the site (first setup only), test and reload Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/apps /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**Access the Dashboard**

The dashboard is accessible on the company network at
`http://10.0.0.36/smartsheet-weekly-reporter/`
