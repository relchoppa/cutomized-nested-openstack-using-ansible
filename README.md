# Customized Nested OpenStack Multi-Node Deployment with Ansible

Ansible playbooks for deploying a highly available, multi-node OpenStack cluster, with Ceph (via cephadm) as the storage backend.

> **Status: archived / no longer actively developed.**
> The lab nodes this was tested on no longer exist, so the playbooks are not guaranteed to work as-is on a fresh environment. Treat this repo as a reference.

---

## Architecture

| Role | Hostname | Description |
|------|----------|-------------|
| Control node | `control-node` | Machine that runs Ansible |
| Controller | `controller-01` to `controller-03` | OpenStack control plane (HA) |
| Compute | `compute-01` to `compute-03` | Nova compute and Neutron agents |
| Internal VIP | `vip.internal` | Internal API endpoint |
| External VIP | `vip.external` | External endpoint |

The IPs in the example topology are lab values. Adjust them to your own network (see [Configuration](#configuration)).

## Components

| Layer | Components |
|-------|------------|
| Database | Galera Cluster, ProxySQL |
| Messaging | RabbitMQ |
| Load balancing | HAProxy |
| Identity | Keystone |
| Image | Glance |
| Placement | Placement |
| Compute | Nova |
| Networking | Neutron (OVS/OVN) |
| Block storage | Cinder (Ceph RBD backend) |
| Storage cluster | Ceph via cephadm |
| Dashboard | Horizon |

TODO: add the OpenStack release and OS version you used (for example `OpenStack <release>` on `<OS>`).

## Repository Structure

```
.
├── ansible.cfg        # Ansible configuration
├── site.yml           # Main playbook
├── inventory/
│   └── hosts.ini      # Inventory (controllers, compute, etc.)
├── group_vars/
│   ├── controllers.yml
│   └── compute.yml
├── collections/       # Ansible collections
└── roles/             # One role per component (galera, keystone, nova, ...)
```

## Prerequisites

- A control node with Ansible installed
- SSH access from the control node to all nodes
- Hostnames resolving on every node (see the `/etc/hosts` template below)
- TODO: minimum resources per node (CPU, RAM, disks for Ceph OSDs, NICs)

## Configuration

1. Edit `inventory/hosts.ini` to match your hosts.
2. Edit `group_vars/controllers.yml` and `group_vars/compute.yml` (VIP addresses, database and service credentials, Ceph settings).
3. Make sure name resolution works on all nodes, for example with `/etc/hosts`:

```
# Controller
172.31.80.182 controller-01
172.31.80.144 controller-02
172.31.80.84  controller-03

# Compute
172.31.80.131 compute-01
172.31.80.87  compute-02
172.31.80.193 compute-03

# VIP
172.31.80.100  vip.internal
172.31.249.100 vip.external

# Control node
172.31.80.153 control-node
```

> **Security note:** the passwords in `group_vars/` (such as `admin` and `password`) are lab defaults. Never use them in production. Store real secrets with [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html).

## Usage

```bash
git clone https://github.com/relchoppa/openstack-automation-deployment-using-ansible.git
cd openstack-automation-deployment-using-ansible

ansible all -i inventory/hosts.ini -m ping
ansible-playbook -i inventory/hosts.ini site.yml
```

TODO: confirm the exact command you used, and whether you ran individual roles with tags.

## Known Issues / Notes

- `roles/fix-eventlet` patches Nova binaries with `eventlet.monkey_patch()` as a workaround for an eventlet and Nova issue on Python 3.12.
- RabbitMQ was the last component being worked on when development stopped.
- TODO: list anything else that was incomplete or untested.

## Roadmap

- [ ] Finish and verify the RabbitMQ setup
- [ ] Move secrets to Ansible Vault
- [ ] Test on a fresh environment
- [ ] Link to the newer project, if one is published

## License

This project is licensed under the [MIT License](LICENSE).
