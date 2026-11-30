# Configuring Sonatype Nexus for a Lightwell demo

To deploy Sonatype Nexus in its entirety automatically, create a vars file containing the definitions you need called extra_vars.yml:

```yaml
---
lw_username: <Lightwell Service Account username>
lw_token: <Lightwell Service Account token>
```

Create an inventory file with the hostname of your Sonatype Nexus host, then to run the install and configure process, run:

```bash
ansible-playbook -i inventory -e @extra_vars.yml setup_sonatype.yml -K
```

(sudo access is needed to install and configure systemd services)

The first time you run the process, a new admin password will be generated for your Nexus install. The playbook writes this out at the end of the output. As soon as you log in the first time you will be asked to change this. Once you've done that, you should specify the new admin password in extra_vars.yml for future runs of this playbook:

```yaml
---
lw_username: <Lightwell Service Account username>
lw_token: <Lightwell Service Account token>
nexus_admin_password: <Your new Nexus admin account password>
```

# Existing Sonatype Nexus Config Automation

To apply default repo configuration on a pre-setup Sonatype Nexus, from this folder create a vars file containing the definitions you need called extra_vars.yml:

```yaml
---
lw_username: <Lightwell Service Account username>
lw_token: <Lightwell Service Account token>
nexus_api_scheme: <http or https>
nexus_api_hostname: <Nexus hostname>
nexus_api_port: <Nexus port number>
nexus_admin_username: <Nexus admin username>
nexus_admin_password: <Nexus admin password>
```

Then run the following ansible command:

```bash
ansible-playbook -i inventory -e @extra_vars.yml set_repo.yml
```

# Manually setting up Sonatype Nexus OSS

You can run Sonatype Nexus OSS as a systemd service by:

``` bash
sudo cp sonatype.volume sonatype.container /etc/containers/systemd/
sudo systemctl daemon-reload
sudo systemctl start sonatype.service
sudo systemctl status sonatype.service
```

You can then access Sonatype Nexus OSS at:

[https://localhost:8083](https://localhost:8083)

To get the admin password:

```bash
sudo podman cp systemd-sonatype:/nexus-data/admin.password .
echo ./admin-password
```

The admin username is 'admin'

