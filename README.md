# n8n-ops: Enterprise-Grade n8n Infrastructure

Professional Ansible framework to deploy, secure, and maintain self-hosted n8n instances. Optimized for high availability, GDPR compliance, and automated client handover.

## Key Features

- **Full Stack Deployment:** n8n, PostgreSQL, Traefik (SSL), and optional Redis/Workers.
- **Security-First:** Automatic local generation of unique encryption keys and passwords.
- **Encrypted Backups:** Daily AES-256 encrypted dumps synced to Scaleway S3.
- **Telegram Monitoring:** Real-time alerts for server uptime and backup success.
- **Automated Handover:** Generates a professional PDF Handover Vault via Pandoc.

## Prerequisites

```bash
sudo dnf install ansible pandoc texlive-xetex-bin texlive-scheme-medium dejavu-sans-fonts
```

## Initial Setup

1. Clone the repository.
2. Create your configuration files from templates:

   ```bash
   cp inventory.ini.example inventory.ini
   cp group_vars/all.yaml.example group_vars/all.yaml
   mkdir -p host_vars
   cp host_vars/client.yaml.example host_vars/sandbox.yaml
   ```

3. Fill in the credentials in `group_vars/all.yaml` (SMTP, S3, Telegram).
4. Define your target server in `inventory.ini`.

## Usage

### Full Deployment
Deploy the entire stack to a new server:

```bash
# Hardening, Deployment, and Backup setup
ansible-playbook provision.yml -l sandbox
ansible-playbook deploy.yml -l sandbox
ansible-playbook backup_setup.yml -l sandbox
```

### PDF Handover Only
To generate the client PDF without server intervention:

```bash
ansible-playbook handover.yaml -l sandbox
```

## Security Note

The following directories and files are ignored by Git to protect sensitive data:

- `secrets/`: Locally generated passwords.
- `vaults/`: Generated client PDFs.
- `inventory.ini`, `group_vars/all.yaml`, `host_vars/*.yaml`
