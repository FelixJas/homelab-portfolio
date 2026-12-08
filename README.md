# Homelab Infrastructure

Infrastructure-as-code for my self-hosted homelab, which I built and run to learn hands-on about virtualization, containers, GitOps and configuration management. Docker Compose stacks are deployed by [Komodo](https://komo.do) straight from Git, [Renovate](https://docs.renovatebot.com) keeps the image versions up to date through pull requests, and [Ansible](https://www.ansible.com) configures and updates the machines.

> This is a sanitized public snapshot of my private infrastructure repository. Hostnames and domains have been changed.

Check out [data-science-portfolio](https://github.com/FelixJas/data-science-portfolio) for my data science centric portfolio.

## Highlights

- **Real users**: used daily by family and friends, so updates, backups and uptime matter
- **GitOps**: (almost) every service is declared in Git and deployed automatically by Komodo
- **Automated updates**: Renovate opens a PR for each new image version, and merging it deploys
- **Ansible for VM setup**, key-only SSH and update runs across all machines
- **Public access** through a WireGuard tunnel to a VPS, with no ports forwarded at home

## Architecture

```mermaid
flowchart LR
    user([Internet user]) --> vps

    subgraph cloud [VPS]
        vps[Pangolin<br/>reverse proxy + tunnel server]
    end

    subgraph pve01 [Proxmox host pve-01]
        subgraph pve01vms [VMs]
            docker[docker-01<br/>main Docker host<br/>+ Nginx Proxy Manager]
            forgejo[forgejo]
            overleaf[overleaf]
        end
        subgraph pve01lxcs [LXCs]
            adguard[adguard<br/>DNS]
            pbs[pbs<br/>Proxmox Backup Server]
            files[file-share<br/>Samba file shares]
        end
    end

    subgraph pve02 [Proxmox host pve-02]
        subgraph pve02vms [VMs]
            gpu[gpu-01<br/>NVIDIA GPU]
        end
    end

    vps <-->|"Newt WireGuard tunnel<br/>(opened from docker-01)"| docker
    lan([LAN user]) --> docker
    docker -- "Immich ML requests" --> gpu
    git[(Git repo)] -- "Komodo resource sync" --> docker
```

- **Proxmox VE** runs the virtual machines and LXC containers. Proxmox Backup Server backs them up.
- **Public access** goes through a small VPS running Pangolin. The `newt` container on `docker-01` opens a WireGuard tunnel to it, and Pangolin forwards public requests through that tunnel to the services. Because the tunnel is opened from the home side, no ports need to be forwarded on the home router.
- **Local access** goes through Nginx Proxy Manager on `docker-01`, with AdGuard Home as the network's DNS server.
- **Network shares** are served over Samba from the `file-share` LXC.
- **GPU offloading:** Immich runs on `docker-01`, but its machine-learning workload (face and object recognition) runs on `gpu-01` with CUDA.

## GitOps workflow

1. All servers, stacks and procedures are declared in [`main.toml`](main.toml). Komodo's resource sync (`Homelab-Sync`) keeps its own state matching this file.
2. Each service has its own folder with a `compose.yaml`. Stacks tagged `auto-deploy` are redeployed by the `update-stacks` procedure, which pulls the repo and then redeploys only the stacks that changed.
3. Renovate ([`renovate.json`](renovate.json)) opens a pull request for every new image version. Merging the PR is the deployment.

## Configuration management (Ansible)

The [`ansible/`](ansible/) folder manages the machines themselves. Containers are deployed only by Komodo, never by Ansible. Playbooks set up new VMs (guest agent, packages, key-only SSH, Docker) and run updates across all machines, including detecting which ones need a reboot. Secrets are managed with Ansible Vault.

## Services

Immich (photos, with machine learning offloaded to the GPU VM), Nextcloud, Jellyfin, Forgejo with a CI runner, BookOrbit, FreshRSS and Actual Budget, plus Komodo, Nginx Proxy Manager and the Newt tunnel client as infrastructure, and more... Also experimented lots with local AI like ollama, but I am "gpu-poor" as they say (RTX 3060 12 GB VRAM).

## Secrets

No secrets are stored in this repository.
- `.env` files are git-ignored.
- Stack secrets are Komodo variables, referenced in `main.toml` as `[[VARIABLE_NAME]]` and filled in at deploy time.
- Ansible's sudo passwords are stored in encrypted Ansible Vault files.

## Next steps

The VMs are currently long-lived and maintained in place. Next, I want to make them disposable, by creating the VMs from code (e.g. OpenTofu) and configuring them automatically (Ansible), so a broken or outdated VM is replaced rather than repaired.
