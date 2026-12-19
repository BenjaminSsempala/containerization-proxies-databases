# Containerization, Proxies and Databases

A Flask app packaged with Docker, put behind an Nginx reverse proxy, then run with a MySQL database through Docker Compose on an EC2 instance built with Terraform and deployed with Ansible.

**Stack:** Docker · Docker Compose · Flask · Nginx · MySQL 8.0 · Terraform · Ansible · AWS EC2

```
Part 1-2:  browser --:8080--> [ nginx ] --flask-app:5000--> [ flask-app ]

Part 3:    curl/browser --:5000--> [ web: Flask ] --db:3306--> [ db: MySQL 8.0 ]
                                                                  |
                                                       volume db_data + init.sql
```

## Highlights

- Deployed the Flask + MySQL stack to a `t3.micro` Amazon Linux 2023 instance in `eu-west-1` with one Terraform apply and one Ansible playbook run; the app answered on port 5000 and the instance was destroyed afterwards (`screenshots/03-multi-container-ec2/`).
- The deploy output shows `web` starting 17 seconds after `db`: `depends_on` with a `mysqladmin ping` healthcheck makes the app wait until MySQL accepts connections.
- MySQL port 3306 is never published, and the security group opens only SSH and port 5000 from a single IP.
- Diagnosed an Nginx container that exited at start-up because `host.docker.internal` does not resolve on Linux, and fixed it by putting both containers on a user-defined network and proxying to the container name.
- Diagnosed an SSH timeout on the first Ansible run: the security group still held the example IP from `terraform.tfvars.example`. Setting the real address and re-applying updated it in place.

## How it works

1. **Dockerfile:** [`01-dockerfile/`](01-dockerfile/) builds a `python:3.11-slim` image for a one-route Flask app. Dependencies are installed before the code is copied, so editing `app.py` does not reinstall Flask.
2. **Reverse proxy:** [`02-nginx-proxy/`](02-nginx-proxy/) builds an `nginx:alpine` image whose config forwards every request to `flask-app:5000`. Both containers share a user-defined network, where Docker's DNS resolves container names.
3. **Compose stack:** [`03-multi-container-ec2/`](03-multi-container-ec2/) runs `web` (Flask) and `db` (`mysql:8.0`). MySQL creates the database and an app user from environment variables, so the app never logs in as root. `db/init.sql` creates and seeds a `tasks` table on first start only, and the `db_data` volume keeps the data across `docker compose down`.
4. **Infrastructure:** Terraform creates the SSH key, security group and instance, and writes the Ansible inventory. Ansible installs Docker, Compose and buildx, copies the app and `.env`, and runs `docker compose up -d --build --wait`. A teardown playbook removes the containers and volume before `terraform destroy`.

## Run it

Requires Docker with Compose v2. The EC2 run used Docker 25.0.14 and Compose v5.8.0.

Parts 1 and 2:

```bash
cd 01-dockerfile
docker build -t flask-app .

docker run -d -p 5000:5000 --name flask-app flask-app
docker network create app-net
docker network connect app-net flask-app

cd ../02-nginx-proxy
docker build -t nginx-proxy .
docker run -d -p 8080:80 --name nginx-proxy --network app-net nginx-proxy
curl http://localhost:8080
```

Part 3, locally:

```bash
cd 03-multi-container-ec2
cp .env.example .env          # fill in the four values
docker compose up -d --build
curl http://localhost:5000    # tasks as JSON
```

Part 3, on EC2 (needs AWS credentials, Terraform and Ansible; set `my_ip` to your address in `terraform.tfvars`):

```bash
cd 03-multi-container-ec2/infra/terraform
cp terraform.tfvars.example terraform.tfvars
terraform init && terraform apply
cd ../ansible && ansible-playbook site.yml

# clean up
ansible-playbook teardown.yml
cd ../terraform && terraform destroy
```

The EC2 host has been destroyed, so the deployment is documented by the screenshots in `screenshots/`.

## Design decisions and trade-offs

- **No published database port:** only `web` can reach MySQL, over the Compose network. The trade-off is that inspecting the database means going through the container.
- **Secrets in `.env`:** Compose refers to `${MYSQL_PASSWORD}` and similar, and `.env`, key files, `.tfvars` and Terraform state are gitignored. A secrets manager would be the next step for anything beyond a demo.
- **Healthcheck gating:** `condition: service_healthy` delays `web` by a few seconds but avoids connection errors while MySQL initialises.
- **Security group limited to one IP:** safer than opening ports to the internet, but a changed IP locks you out until `terraform apply` is re-run.
- **Amazon Linux 2023 via public SSM parameter:** always the latest AMI, so the image can differ between runs.
- **Terraform plus Ansible:** more files than clicking in the console, but the server can be created and removed repeatably. The manual steps are kept in the Part 3 README.

## Repository layout

| Path | What |
|---|---|
| `01-dockerfile/` | Flask app and Dockerfile |
| `02-nginx-proxy/` | Nginx image and proxy config |
| `03-multi-container-ec2/` | Compose file, MySQL init script, Flask app, Terraform and Ansible |
| `screenshots/` | Browser, `docker ps`, deploy and teardown output for each part |

---
Built during the AmaliTech DevOps programme.
