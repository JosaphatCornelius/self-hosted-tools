# Vikunja

A Docker Compose deployment of [Vikunja](https://vikunja.io), a self-hosted to-do and project management app, for keeping tasks on your own infrastructure.

## Tech Stack

* **Core:** Vikunja 2.9.1
* **Database:** PostgreSQL (external)
* **Infrastructure:** Docker Compose, Apache APISIX

## Quick Start

### Prerequisites

* Docker with the Compose plugin
* Existing Docker networks named `apisix_frontend` and `database_net`
* A PostgreSQL server reachable on `database_net`, with a database named `vikunja` and a user that owns it

### Configuration

Create a `.env` file next to `docker-compose.yml`:

```env
APP_URL=https://tasks.example.com
APP_SECRET=replace-with-a-long-random-string
DB_HOST=postgres
DB_USERNAME=vikunja
DB_PASSWORD=replace-with-your-password
```

You can generate a secret with `openssl rand -hex 32`. Do not commit `.env` to version control.

### Run

```bash
# Clone the repository
git clone https://github.com/JosaphatCornelius/self-hosted-tools.git
cd vikunja

# Create data directories and make them writable by the container user
mkdir files db
sudo chown 1000 files db

# Start the service
docker compose up -d
```

## Usage

Open your `APP_URL` in a browser and register an account.

No ports are published by default. Configure an APISIX route to `http://vikunja:3456`. For direct local access, uncomment the `ports` section in `docker-compose.yml`, set `APP_URL=http://localhost:3456`, and run `docker compose up -d` again.

The API documentation is available at `<APP_URL>/api/v1/docs`. To check that the API is responding:

```bash
curl https://tasks.example.com/api/v1/info
```

To view the logs:

```bash
docker compose logs -f vikunja
```

## Contributing & License

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Distributed under the [License Name] License. See `LICENSE` for more information.
