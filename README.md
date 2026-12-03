# Ansible Collection - fabos.docker_swarm

The collection provides playbooks for installing and uninstalling of docker swarm on target hosts, scaling up and down of worker nodes (see "setup" role) and deploying and undeploying of container based on docker-compose files (see "use" role).


The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository). A job targets a plain list of resources (`slm.resource_ids`); there is no primary host. Every cluster
member is in the inventory group `ssh` and in the group of its member type, `docker_manager` or `docker_worker`. The
first host of `docker_manager` (request order) initialises the swarm. In scale jobs the worker that is added or removed
is additionally in the group `scale_target`; existing members only have their member type groups. The playbooks target
these groups (never `all`, which includes `localhost`) and use no `inventory_helper`. The swarm join tokens are
handled with `no_log` and are never returned. Nothing is installed at job start: the collections of
`collections/requirements.yml` and the role of `roles/requirements.yml` are baked into the image
`ghcr.io/eclipse-slm/ansible-ee-docker-swarm`.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-docker-swarm`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker-swarm:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition (`capability.json`) references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-docker-swarm:1.1.0` and `1.1.0`.
