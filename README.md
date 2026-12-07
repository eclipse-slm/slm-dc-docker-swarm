# Eclipse SLM capability: Docker Swarm cluster

This repository is a deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm). It sets up a
[Docker Swarm](https://docs.docker.com/engine/swarm/) cluster on several hosts, scales its workers up and down and
deploys / undeploys services on it as Docker stacks from Docker Compose files.

### Cluster member types

| Member type (inventory group) | Name in the SLM | Minimum number | Scalable |
|---|---|---|---|
| `docker_manager` | Manager | 3 | no |
| `docker_worker` | Worker | 1 | yes |

The first host of `docker_manager` initialises the swarm (advertise address: its default IPv4 address); the other
managers and the workers join it with the join tokens of the first manager. The join tokens are handled with
`no_log` and are never returned.

### Actions

- **INSTALL** (`install.yml`): installs Docker on all hosts with the role `docker`
  ([eclipse-slm/slm-ansible-role-docker](https://github.com/eclipse-slm/slm-ansible-role-docker) 1.0.11). On the
  managers, it installs the Python package `jsondiff`, opens port 2377/tcp in iptables and, if `firewalld` is running,
  opens 2376/tcp, 2377/tcp, 7946/tcp+udp and 4789/udp. Then the first manager initialises the swarm and the other
  managers and the workers join it (on CentOS with the `docker swarm` CLI, otherwise with
  `community.docker.docker_swarm`).
- **UNINSTALL** (`uninstall.yml`): all hosts leave the swarm (forced) and Docker is uninstalled (role `docker`,
  `state: absent`).
- **SCALE_UP** (`scaleup.yml`): installs Docker on the host in `scale_target` and joins it as worker.
- **SCALE_DOWN** (`scaledown.yml`): the host in `scale_target` leaves the swarm, Docker is uninstalled on it and its
  node is removed from the swarm on the first manager.
- **DEPLOY** (`deploy.yml`, role `use`, on the first manager): deploys `docker_compose_file` as stack `service_id`
  (`community.docker.docker_stack`).
- **UNDEPLOY** (`undeploy.yml`, on the first manager): removes the stack `service_id` and its volumes (label
  `com.docker.stack.namespace=<service_id>`).

`scale_target` is the inventory group of the one host that is added or removed by a scale job (exactly one host); it
is also in `ssh` and in the group of its member type. Scaling only applies to workers.

Supported targets: Ubuntu 22.04, CentOS Stream 9, Raspbian (Python >= 3.9 on the hosts); tested on Jenkins: see
[Tests](#tests). The capability supports the deployment types `DOCKER_CONTAINER` and `DOCKER_COMPOSE`; all hosts use
the connection type `ssh`. The playbooks return no results (`set_stats`).

### Parameters

| Action | Variable | Description |
|---|---|---|
| DEPLOY | `service_id` | Id of the service instance; used as stack name |
| DEPLOY | `docker_compose_file` | Content of the Docker Compose file |
| UNDEPLOY | `service_id` | Id of the service instance whose stack is removed |

## Usage with Eclipse SLM

1. Import the capability in the SLM by repository URL and tag (*Resource Management → Capabilities → Import*), e.g.
   `https://github.com/eclipse-slm/slm-dc-docker-swarm` and tag `1.1.0`. The SLM fills `repo` and `ref` of every
   action from this URL and tag and replaces `${capability.version}` in the image with the tag.
2. Create a cluster in the *Clusters* view of the SLM UI: choose the capability Docker-Swarm and assign at least 3
   resources as Manager and 1 as Worker. Workers can be added and removed later (scale up / down).
3. Deploy service offerings of deployment type `DOCKER_CONTAINER` or `DOCKER_COMPOSE` on the cluster.

The playbooks follow the contract of the SLM `ansible_service` (playbook contract `1.0`, see
`docs/development/playbook-migration.md` in the SLM repository). A job targets a plain list of resources
(`slm.resource_ids`); there is no primary host. Every cluster member is in the inventory group `ssh` and in the group
of its member type. The playbooks never target `all` (which includes `localhost`), use no `inventory_helper` and install
nothing at job start.

## Usage without Eclipse SLM

The playbooks can be run with plain `ansible-playbook`; they read no `slm` / `slm_secrets` variables. Inventory
(`inventory.ini`), hosts reachable as a user with `sudo`:

```ini
[docker_manager]
manager-1 ansible_host=192.168.1.11
manager-2 ansible_host=192.168.1.12
manager-3 ansible_host=192.168.1.13

[docker_worker]
worker-1 ansible_host=192.168.1.21

# only for scaleup.yml / scaledown.yml: the one worker to add or remove (also add it to docker_worker)
[scale_target]
# worker-2 ansible_host=192.168.1.22

[ssh:children]
docker_manager
docker_worker
scale_target

[all:vars]
ansible_user=ubuntu
```

Extra vars for DEPLOY / UNDEPLOY (`vars.yml`; the other actions need none):

```yaml
service_id: my-service
docker_compose_file: |
  services:
    web:
      image: nginx:1.27
      ports:
        - "8080:80"
```

Dependencies, either

- installed locally:

  ```bash
  ansible-galaxy collection install -r collections/requirements.yml
  ansible-galaxy role install -r roles/requirements.yml
  ansible-playbook -i inventory.ini install.yml
  ansible-playbook -i inventory.ini deploy.yml -e @vars.yml
  ```

- or by running inside the execution environment image of the capability (working directory `/runner`, user
  `1000:0`, home `/home/runner`; the SSH keys must be readable by uid 1000):

  ```bash
  docker run --rm -v "$PWD:/runner/project" -v ~/.ssh:/home/runner/.ssh:ro \
    ghcr.io/eclipse-slm/ansible-ee-docker-swarm:1.1.0 \
    ansible-playbook -i /runner/project/inventory.ini /runner/project/deploy.yml -e @/runner/project/vars.yml
  ```

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-docker-swarm`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker-swarm:X.Y.Z`, the branch
`main` builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-docker-swarm:${capability.version}`; the SLM replaces the placeholder with the imported
tag, so playbooks and image always have the same version.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts**. Supported targets are Ubuntu 22.04 (tested on
Jenkins), CentOS Stream 9 and Raspbian (scenarios exist, not run). Ubuntu 20.04 and 18.04 and CentOS 8 and 7 are no
longer supported (system Python older than 3.9) and are no longer tested; at your own risk they can still be used with a
newer Python (e.g. built by the role `slm-ansible-role-python`) and `ansible_python_interpreter` pointing to it.
Capability versions up to 1.1.x run on the base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (ansible-core 2.17,
Python 3.7 or newer on the targets).

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections, roles and Python packages the SLM runs them with
([eclipse-slm/slm#97](https://github.com/eclipse-slm/slm/issues/97)). The test image
`ghcr.io/eclipse-slm/ansible-ee-docker-swarm:<tag>-molecule` is the execution environment plus molecule and the molecule
drivers (OpenStack, vSphere, docker), built by `.github/workflows/build-execution-environment.yml` next to the execution
environment (tag `X.Y.Z` -> `:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**VM tests on Jenkins** (`Jenkinsfile`, vSphere): one parallel branch per platform runs in the test image (as root) and

1. installs the test-only create/destroy role `molecule_vsphere`
   ([eclipse-slm/molecule_vsphere](https://github.com/eclipse-slm/molecule_vsphere)) from the root `requirements.yml`
   (nothing of the execution environment is installed at test time),
2. creates the VMs (5 VMs per platform: 3 managers, 2 workers; one of them is the host added / removed by scale up /
   down) and runs install, scale up, scale down (role `setup`), deploy, undeploy (role `use`), uninstall as molecule
   scenarios `<step>-<platform>`,
3. destroys the VMs.

Image: `ghcr.io/eclipse-slm/ansible-ee-docker-swarm:<tag>-molecule` for a tag build, `:main-molecule` for all other
builds; the job parameter / environment variable `MOLECULE_TEST_IMAGE` overrides it. Branch builds therefore use the
execution environment of `main`: a change of `execution-environment/` is tested on Jenkins only after its merge (the
pull request build of the image in GitHub Actions covers the image itself). Credentials: `VSPHERE_USER`,
`VSPHERE_PASSWORD` (Jenkins credential `jenkins_infra_account`) and `VSPHERE_HOSTNAME` (Jenkins environment), read by
`molecule_vsphere`. Jenkins does not report its results to GitHub.

There are **no container tests** in GitHub Actions for this capability: a Docker Swarm with several managers and workers
needs several hosts with their own Docker daemons, kernels and overlay networking. Approach and limits:
`ee/README.md` (section *Molecule tests*) in [eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | Jenkins (vSphere VMs) | GitHub Actions (containers) |
|---|---|---|
| Ubuntu 22.04 | ✓ template `ubuntu-22-04` | – |
| CentOS Stream 9, Raspbian | – (scenarios exist, not in the `Jenkinsfile`; `*-os` scenarios: OpenStack variant, not run) | – |
| Ubuntu 21.10, 20.04, 18.04, CentOS 8, 7 | – (not supported: system Python < 3.9; scenarios remain, not run) | – |

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | AWX based execution |
| 1.4.0 | – | – | not part of the default import |
| 1.5.0 | 1.1.0 | 1.0 | `ansible_service`; development import |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): a capability
is compatible if its contract has the same major version as the one of the SLM and a minor version less than or equal
to it; the SLM rejects incompatible capabilities at import.

## License

MIT License, see [LICENSE](LICENSE).
