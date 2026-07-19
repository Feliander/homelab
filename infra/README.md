## Intro
Local micro infrastructure. Based on qemu/kvm hypervisor.

## What's inside?

### 1. Nginx

Only one web entrypoint.
Must be configured with [ansible nginx role](https://github.com/Feliander/ansible?tab=readme-ov-file#install-pyenv-and-any-python-version).

### 2. Gitlab server

Based on [docs](https://docs.gitlab.com/install/package/ubuntu/?tab=Community+Edition).

Config is placed in `/etc/gitlab/gitlab.rb`. See [configure docs](https://docs.gitlab.com/omnibus/settings/configuration/#configure-the-external-url-for-gitlab).

### 3. Gitlab runner

Based on [docs](https://docs.gitlab.com/runner/install/linux-repository/).

To create a runner via API

    curl --request POST   --header "PRIVATE-TOKEN: glpat-4ripvgH2GG8IYxfBudR3F286MQp1OjEH.01.0w0sn5y8y"   --data "runner_type=instance_type"   --url "http://gitlab.local/api/v4/user/runners"

Example response

    {"id":1,"token":"glrt-hiQFGTTRfIALgWK5TUF70W86MQp0OjEKdToxCw.01.120cww0pt","token_expires_at":null}

To register the runner

    sudo gitlab-runner register   --non-interactive   --url "http://gitlab.local/"   --token "glrt-hiQFGTTRfIALgWK5TUF70W86MQp0OjEKdToxCw.01.120cww0pt"   --executor "shell"   --description "main-shell-runner"

Gitlab runner config stores in `/etc/gitlab-runner/config.toml`

How can I obtain personal access token?

## Is that all?

For now, yes. In the future, it will also include k8s, vault, and observability tools.