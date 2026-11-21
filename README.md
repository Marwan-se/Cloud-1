# Cloud-1

Automated, one-command deployment of a containerized WordPress stack to one or more Ubuntu servers, using **Ansible** and **Docker Compose**.

Point it at a fresh Ubuntu VM with SSH and Python, run the playbook, and you get a working WordPress site served over HTTPS, with phpMyAdmin and a MariaDB database behind it. Data survives reboots and redeployments, and re-running the playbook is safe.

## Features

- **Fully automated**: installs Docker, writes the configuration, generates a TLS certificate, and starts every service.
- **One process per container**: Nginx, PHP-FPM (WordPress), MariaDB, and phpMyAdmin each run in their own container on a private Compose network.
- **HTTPS by default**: HTTP is redirected to HTTPS, and a self-signed certificate is generated for the server's IP.
- **Persistent data**: the database and WordPress files (uploads, themes, plugins) live in named Docker volumes.
- **Survives reboots**: Docker starts on boot and every long-running container uses `restart: always`.
- **Idempotent**: running the playbook again converges to the same state without breaking anything.
- **Multi-host**: add more servers to the inventory and they are deployed in parallel.
- **No secrets in the code**: passwords come from an Ansible Vault file that is kept out of Git.

## Architecture

```mermaid
flowchart LR
    user([Browser]) -- "80 / 443" --> nginx

    subgraph host[Ubuntu server]
        subgraph net[Compose network]
            nginx[Nginx<br/>TLS + routing]
            wp[WordPress<br/>PHP-FPM :9000]
            pma[phpMyAdmin<br/>:80]
            db[(MariaDB<br/>:3306)]
            init[[wordpress-init<br/>WP-CLI, one-shot]]
        end
        wpvol[(wordpress_data)]
        dbvol[(mariadb_data)]
    end

    nginx -- "/ (FastCGI)" --> wp
    nginx -- "/phpmyadmin/" --> pma
    wp --> db
    pma --> db
    init --> db
    wp --- wpvol
    init --- wpvol
    nginx -. read-only .- wpvol
    db --- dbvol
```

| Service | Image | Role |
| --- | --- | --- |
| `nginx` | `nginx:stable` | The only container with published ports (80, 443). Terminates TLS, redirects HTTP to HTTPS, serves static files, and routes requests by URL path. |
| `wordpress` | `wordpress:php8.3-fpm` | Runs WordPress under PHP-FPM. |
| `mariadb` | `mariadb:10.11` | Stores posts, users, and settings. Not reachable from outside the Compose network. |
| `phpmyadmin` | `phpmyadmin:5.2-apache` | Web UI for the database, served under `/phpmyadmin/`. |
| `wordpress-init` | `wordpress:cli-php8.3` | One-shot job that installs WordPress, creates the admin and author accounts, and activates the theme on first deployment, then exits. |

### Routing

| URL | Destination |
| --- | --- |
| `http://<host>/*` | `301` redirect to HTTPS |
| `https://<host>/` | WordPress |
| `https://<host>/wp-admin/` | WordPress admin |
| `https://<host>/phpmyadmin/` | phpMyAdmin |

## Requirements

**Control machine** (where you run Ansible):

- Ansible (`ansible-core` 2.15 or newer recommended)
- The `community.docker` collection (installed from `requirements.yaml`)

**Target server(s)**:

- Ubuntu 22.04 LTS or a compatible distribution
- SSH access with a user that can `sudo`
- Python 3
- Inbound TCP **22**, **80**, and **443** allowed by your cloud provider's firewall (for example an Azure Network Security Group or an AWS security group), and nothing else

Any provider works (AWS, GCP, Azure, Scaleway, DigitalOcean, a local VM, …). A small instance with 1 vCPU and 1–2 GB of RAM is enough.

## Quick start

### 1. Clone and install dependencies

```bash
git clone <this-repo-url> cloud-1
cd cloud-1
ansible-galaxy collection install -r requirements.yaml
```

### 2. Describe your servers

```bash
cp inventory/hosts.example.yaml inventory/hosts.yaml
```

Edit `inventory/hosts.yaml`:

```yaml
all:
  children:
    myhosts:
      hosts:
        web-1:
          ansible_host: 203.0.113.10
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ~/.ssh/cloud-1.pem
          ansible_python_interpreter: /usr/bin/python3
```

`ansible_host` is also used as the WordPress site URL and as the subject of the TLS certificate.

### 3. Set the configuration and secrets

Non-secret settings live in `inventory/group_vars/myhosts/main.yaml`:

```yaml
db_name: wordpress
db_user: wp_user
wp_admin_user: siteowner
wp_admin_email: owner@example.com
wp_author_user: writer
wp_author_email: writer@example.com
```

Passwords go in an encrypted Vault file:

```bash
ansible-vault create inventory/group_vars/myhosts/vault.yaml
```

with these keys (see `vault.example.yaml`):

```yaml
vault_db_password: "<strong password>"
vault_db_root_password: "<strong password>"
vault_wp_admin_password: "<strong password>"
vault_wp_author_password: "<strong password>"
```

`vault.yaml` and `hosts.yaml` are listed in `.gitignore`. Keep them, your SSH key, and your Vault password out of the repository.

### 4. Deploy

```bash
ansible-playbook -i inventory/hosts.yaml site.yaml --ask-vault-pass
```

When it finishes, open `https://<your-server-ip>/`. The certificate is self-signed, so your browser will show a warning the first time.

## Usage

### Deploy only part of the stack

Each service has its own role and tag. The `docker` and `app` roles always run.

```bash
ansible-playbook -i inventory/hosts.yaml site.yaml --ask-vault-pass --tags nginx
```

Available tags: `mariadb`, `wordpress`, `phpmyadmin`, `nginx`.

### Deploy to several servers

Add more hosts under `myhosts` in the inventory and run the same command. Ansible deploys them in parallel (5 at a time by default; change it with `-f`). Check the targets first with:

```bash
ansible-playbook -i inventory/hosts.yaml site.yaml --list-hosts
```

### Check the stack on a server

```bash
cd /opt/cloud-1
sudo docker compose ps -a
sudo docker compose logs -f nginx
```

`nginx`, `wordpress`, `mariadb`, and `phpmyadmin` should be `running`. `wordpress-init` should show `Exited (0)`.

### Reset a server

```bash
cd /opt/cloud-1
sudo docker compose down --volumes
```

> [!WARNING]
> `--volumes` permanently deletes the database and all WordPress files.

## How it works

The playbook (`site.yaml`) applies these roles in order:

| Role | What it does |
| --- | --- |
| `docker` | Installs Docker Engine and Compose v2 from the Ubuntu repositories and enables Docker at boot. |
| `app` | Copies `docker-compose.yml` to `/opt/cloud-1/` and renders `/opt/cloud-1/.env` (mode `0600`) from the inventory and Vault variables. |
| `mariadb` | Starts the database container (the next roles wait for it to be healthy through `depends_on`). |
| `wordpress` | Copies the PHP upload settings (`uploads.ini`) and starts PHP-FPM, recreating it when those settings change. |
| `phpmyadmin` | Starts phpMyAdmin. |
| `nginx` | Copies the Nginx configuration, generates the self-signed certificate (once), and starts Nginx, which also triggers the one-shot `wordpress-init` job. Nginx is recreated only when its configuration changes. |

Startup order on first deploy is enforced with Compose health checks: MariaDB must be healthy before WordPress and phpMyAdmin start, PHP-FPM must be listening before `wordpress-init` runs, and Nginx waits for `wordpress-init` to finish. After a reboot, Docker restarts the containers by itself; Nginx resolves upstreams at request time, so it starts even if the other containers are not up yet.

## Repository layout

```
.
├── ansible.cfg
├── site.yaml                     # main playbook
├── requirements.yaml             # Ansible collections
├── inventory/
│   ├── hosts.example.yaml        # copy to hosts.yaml
│   └── group_vars/myhosts/
│       ├── main.yaml             # non-secret settings
│       └── vault.example.yaml    # copy to vault.yaml and encrypt
└── roles/
    ├── docker/                   # Docker Engine + Compose v2
    ├── app/
    │   ├── files/stack/docker-compose.yml
    │   └── templates/stack.env.j2
    ├── mariadb/
    ├── wordpress/
    │   └── files/uploads.ini     # PHP upload limits
    ├── phpmyadmin/
    └── nginx/
        └── files/nginx.conf
```

## Security notes

- Only Nginx publishes ports. MariaDB, PHP-FPM, and phpMyAdmin are reachable only on the internal Compose network.
- The MariaDB `root` account is restricted to `localhost` inside its container, so it cannot be used through phpMyAdmin. Sign in to phpMyAdmin with the application database user.
- Restrict inbound traffic to TCP 22, 80, and 443 in your provider's firewall (for example an Azure Network Security Group).
- Uploads are limited to 64 MB (Nginx `client_max_body_size` and PHP `upload_max_filesize` / `post_max_size`).
- Nginx denies access to `wp-config.php` and to hidden files.
- The generated `.env` file and TLS private key are readable only by `root`.

## Troubleshooting

| Symptom | Things to check |
| --- | --- |
| Playbook cannot connect | SSH user, key path, and that port 22 is open. Try `ansible -i inventory/hosts.yaml myhosts -m ping`. |
| `502 Bad Gateway` | `sudo docker compose ps -a` and `sudo docker compose logs wordpress` on the server. |
| WordPress redirects to the wrong address | `SITE_URL` in `/opt/cloud-1/.env` comes from `ansible_host`. WordPress stores the URL on first install, so after changing it update it with WP-CLI or reset the volumes. |
| `413 Request Entity Too Large` on upload | The file is larger than the 64 MB limit in `roles/nginx/files/nginx.conf` and `roles/wordpress/files/uploads.ini`. |
| Browser certificate warning | Expected with the self-signed certificate. |

## Cleaning up cloud resources

If you deployed to a paid cloud instance, stop or delete it when you are done, along with any attached disks and public IPs, to avoid charges.
