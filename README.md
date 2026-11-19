# Cloud-1

Cloud-1 is a 42 project that automates the deployment of a WordPress site on an Ubuntu server. A single Ansible playbook installs Docker, configures the application, generates a TLS certificate, and starts the stack with Docker Compose.

## Services

| Service | Purpose |
| --- | --- |
| Nginx | Publishes ports 80 and 443, redirects HTTP to HTTPS, and routes requests to WordPress or phpMyAdmin. |
| WordPress and PHP-FPM | Runs the site and executes PHP requests from Nginx. |
| MariaDB | Stores WordPress posts, users, and settings. |
| phpMyAdmin | Provides browser access to the database at `/phpmyadmin/`. |
| WP-CLI | Initializes WordPress and creates the administrator and author accounts on the first deployment. |

The stack uses official Docker images. Nginx is the only container that publishes ports on the host. MariaDB and PHP-FPM communicate with the other services over the Compose network.

## Repository layout

| Path | Purpose |
| --- | --- |
| `site.yaml` | Main Ansible playbook. |
| `requirements.yaml` | Ansible collection dependencies. |
| `inventory/` | Deployment targets and group variables. |
| `roles/docker/` | Installs Docker Engine and Compose v2 and enables Docker at boot. |
| `roles/app/` | Copies the Compose stack, generates `.env` and the TLS certificate, and starts the services. |

## Deployment

You need Ansible on your local machine and an Ubuntu 22.04 LTS or compatible VM with Python 3, SSH, and an account with `sudo` access. Allow inbound TCP ports 22, 80, and 443 in the VM’s network rules.

### 1. Install Ansible dependencies

From the repository root, run:

```bash
ansible-galaxy collection install -r requirements.yaml
```

### 2. Configure the inventory

Create `inventory/hosts.yaml` with your VM’s public IP, SSH username, and local private key path. Replace the example values below.

```yaml
all:
  children:
    myhosts:
      hosts:
        cloud-1:
          ansible_host: 203.0.113.10
          ansible_user: azureuser
          ansible_ssh_private_key_file: ~/.ssh/cloud-1.pem
          ansible_python_interpreter: /usr/bin/python3
```

Ansible uses the inventory IP to set the WordPress site URL and generate the TLS certificate. Keep your SSH private key outside the repository.

### 3. Configure credentials

Edit `inventory/group_vars/myhosts/main.yaml` to set the database name, usernames, and email addresses.

Create an encrypted Vault file for the passwords:

```bash
ansible-vault create inventory/group_vars/myhosts/vault.yaml
```

If you already have a Vault file and its unlock password, use `ansible-vault edit` instead. Use the following keys and replace each placeholder with a strong password:

```yaml
vault_db_password: "REPLACE_ME"
vault_db_root_password: "REPLACE_ME"
vault_wp_admin_password: "REPLACE_ME"
vault_wp_author_password: "REPLACE_ME"
```

Keep the Vault unlock password and plaintext credentials out of Git. Ansible reads these variables and generates `/opt/cloud-1/.env` on the VM during deployment.

### 4. Run the playbook

```bash
ansible-playbook -i inventory/hosts.yaml site.yaml --ask-vault-pass
```

## Verify the deployment

Replace `<VM_IP>` with the VM’s public IP. The generated certificate is self-signed, so the browser will show a certificate trust warning.

| Address | Expected result |
| --- | --- |
| `http://<VM_IP>/` | Redirects to HTTPS. |
| `https://<VM_IP>/` | Displays the WordPress site. |
| `https://<VM_IP>/wp-admin/` | Opens the WordPress admin login. |
| `https://<VM_IP>/phpmyadmin/` | Opens phpMyAdmin. Sign in with the database username and password. |

On the VM, check the services:

```bash
cd /opt/cloud-1
sudo docker compose ps -a
```

Nginx, WordPress, MariaDB, and phpMyAdmin should be running. `wordpress-init` should show `Exited (0)` once setup completes.

## Persistence and repeat deployments

The `mariadb_data` volume stores the database. The `wordpress_data` volume stores uploads, themes, plugins, and other WordPress files. To test persistence, publish a post with an uploaded image, reboot the VM, and check that the site, post, and image are still available. You can also rerun the playbook and check the same data again.

For a multi-host deployment, add the other VMs under `myhosts` and run the same playbook. Use `--list-hosts` to check which hosts the playbook will target.

`docker compose down --volumes` deletes the database and WordPress volumes. Use it only when you intend to reset the site.