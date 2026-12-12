# Jenkins Remoting: isolated, multi-architecture agents

This lab runs a local Jenkins controller and two inbound agents: Linux amd64 and Linux arm64. Agents connect over the Jenkins WebSocket remoting transport, so only the controller's web port is exposed to the host. The controller is configured to run no builds; the sample pipeline sends work to both labeled agents.

## Requirements

- Docker Desktop or Docker Engine with the Compose plugin
- An amd64 host, or an ARM64 host with amd64 emulation enabled, to run both services as written
- About 4 GB of available memory for Jenkins and the two agents

The `linux-arm64` service requests an ARM64 container. Docker Desktop on an amd64 machine may need ARM emulation enabled. For a real ARM machine, the ARM64 job runs natively. The amd64 service similarly uses amd64 emulation when hosted on ARM.

## Start the controller

Run these commands from the repository folder. Jenkins listens on host port 8098 and container port 8080:

```sh
docker compose up -d jenkins
docker compose logs -f jenkins
```

Open the **Jenkins controller** at [http://localhost:8098](http://localhost:8098), complete the setup wizard, and install the suggested plugins (including Pipeline). The Docker WebServer project uses port 8080; Jenkins uses port 8098.

If Jenkins asks for its initial administrator password, open a second terminal in this directory and run:

```sh
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

## Create inbound nodes

In Jenkins, open **Manage Jenkins → Nodes → New Node** and create these two permanent nodes:

| Node name | Remote root directory | Labels | Launch method |
| --- | --- | --- | --- |
| `linux-amd64` | `/home/jenkins/agent` | `linux amd64` | **Launch agent by connecting it to the controller** |
| `linux-arm64` | `/home/jenkins/agent` | `linux arm64` | **Launch agent by connecting it to the controller** |

Set each node's executors to `1`. Save each node and copy its agent secret from the node details page. Do not use the controller's built-in node for builds.

Copy `.env.example` to `.env`, replace both placeholder values with the corresponding node secrets, then start the agents:

```sh
docker compose up -d linux-amd64 linux-arm64
docker compose ps
```

Keep `.env` private. It is excluded from version control. If a secret is exposed, rotate it by removing and recreating that node in Jenkins.

## Run the sample pipeline

Create a **Pipeline** job in Jenkins. Select **Pipeline script from SCM** if you have placed this project in a Git repository; otherwise paste the contents of `Jenkinsfile` into the job's Pipeline script field. Run the job and confirm the two stages execute on agents whose `uname -m` output matches their labels.

## Public report preview

The public Pages workflow and sample report are committed. To publish them, open **Settings → Pages** for this repository and set **Source** to **GitHub Actions**. GitHub will then deploy the site at [https://annemsreeja267-dev.github.io/taask-1/](https://annemsreeja267-dev.github.io/taask-1/). The page contains sample data, not a live Jenkins connection.

## Build reports

The Jenkinsfile creates and archives a report from each actual pipeline run. Open the build in Jenkins at localhost:8098, then select **Artifacts → reports/build-report.html**.

For a sample report page that works without Docker, run `node .\\serve-local.js` from this directory and open [http://localhost:8107](http://localhost:8107). Keep the terminal open while viewing it. This sample is not live Jenkins data.

## Security and isolation notes

- The controller listens on host loopback only (`127.0.0.1:8098`). Keep it behind authenticated access and TLS before exposing it to a network.
- Agents join a private Compose bridge and use WebSocket remoting over the controller's HTTP endpoint. No inbound agent TCP port is published.
- The controller has no host workspace mount. Agents run as UID 1000 with a read-only root filesystem, a bounded writable in-memory workspace, dropped Linux capabilities, `no-new-privileges`, and a separate bounded temporary filesystem.
- These containers provide useful process and filesystem isolation for a lab, not a hardened hostile-code boundary. Use dedicated VMs or separate hosts, restricted credentials, and network policy for untrusted builds.
- Pin image digests and use a managed secret store before using this as a production deployment.

## Stop and reset

```sh
docker compose down
```

To also delete Jenkins configuration and build history, remove the `jenkins_home` volume:

```sh
docker compose down -v
```

