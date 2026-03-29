# Ansible Web Infrastructure

## What It Does

Automates deployment of a load-balanced web server environment using Ansible. Sets up Apache + PHP web servers behind HAProxy load balancer with Docker-compatible configuration.

## Key Components

- **Web Servers** (2x): Apache + PHP serving dynamic server info pages
- **Load Balancer** (1x): HAProxy distributing traffic with round-robin algorithm
- **Dynamic Dashboard**: PHP page displaying hostname, OS, IP, RAM, and current time

## File Structure

```
ansible_test/
├── site.yml                 # Main playbook - orchestrates entire infrastructure
├── install_apache.yml        # Standalone Apache + PHP installation
├── remove_apache.yml         # Cleanup playbook - removes default files
├── inventory                # Server definitions (webservers + loadbalancer)
├── index.php.j2            # Dashboard template with server information
└── roles/
    ├── webserver/           # Apache + PHP server role
    │   ├── tasks/main.yml
    │   └── handlers/main.yml
    └── haproxy/            # Load balancer role
        ├── tasks/main.yml
        └── templates/haproxy.cfg.j2
```

## How It Works

1. **site.yml** updates all servers, then deploys web servers and load balancer
2. **webserver role** installs Apache + PHP, deploys dashboard page
3. **haproxy role** installs and configures load balancer with auto-discovery
4. **Dashboard** shows real-time server info on each web server

## Usage

```bash
# Deploy complete infrastructure
ansible-playbook site.yml

# Install only web servers
ansible-playbook install_apache.yml

# Clean up default files
ansible-playbook remove_apache.yml
```

## Technical Features

- **Docker Compatible**: Works with containerized environments
- **Auto Discovery**: HAProxy automatically finds web servers from inventory
- **Dynamic Content**: PHP dashboard displays live server metrics
- **Role-Based**: Modular Ansible structure for maintainability
- **Cross-Platform**: Supports Ubuntu/Debian systems
