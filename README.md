# Bark

<img src="https://wx3.sinaimg.cn/mw690/0060lm7Tly1g0nfnjjxbbj30sg0sg757.jpg" width=200px height=200px />

[Bark](https://github.com/Finb/Bark) is an iOS App which allows you to push customed notifications to your iPhone.

## Installation

### For Docker User

![Docker Automated build](https://img.shields.io/docker/automated/finab/bark-server.svg) ![Image Size](https://img.shields.io/docker/image-size/finab/bark-server?sort=date) ![License](https://img.shields.io/github/license/finb/bark-server)

The docker image is already available, you can use the following command to run the bark server:

``` sh
docker run -dt --name bark -p 8080:8080 -v `pwd`/bark-data:/data finab/bark-server
```

You can also use the GitHub Container Registry image:

``` sh
docker run -dt --name bark -p 8080:8080 -v `pwd`/bark-data:/data ghcr.io/finb/bark-server
```

If you use the docker-compose tool, you can copy docker-copose.yaml under this project to any directory and run it:

``` sh
mkdir bark-server && cd bark-server
curl -sL https://github.com/Finb/bark-server/raw/master/deploy/docker-compose.yaml > docker-compose.yaml
docker compose up -d
```

### For General User 

- 1、Download precompiled binaries from the [releases](https://github.com/Finb/bark-server/releases) page
- 2、Add executable permissions to the bark-server binary: `chmod +x bark-server`
- 3、Start bark-server: `./bark-server --addr 0.0.0.0:8080 --data ./bark-data`
- 4、Test the server: `curl localhost:8080/ping`

**Note: Bark-server uses the `/data` directory to store data by default. Make sure that bark-server has permission to write to the `/data` directory, otherwise use the `-d` option to change the directory.**

### For Alpine Linux (this fork)

The **Alpine binaries** GitHub Actions workflow builds static Linux binaries
with `CGO_ENABLED=0` for `amd64` and `arm64`. They do not need glibc or a
compatibility layer. Each build starts the server on Alpine 3.23 and checks
`/ping` and BoltDB creation before uploading the artifacts.

- Run **Actions → Alpine binaries → Run workflow**, or push to `master`.
- Download `bark-server-alpine-amd64` for an x86_64 Alpine server such as CDT.
- Pushing a `v*` tag starts **Release all binaries**, which waits for the full
  upstream platform build and both Alpine checks before publishing one Release
  with all binaries and `SHA256SUMS`. No DockerHub credentials are needed.

After extracting the artifact, verify and run it:

```sh
sha256sum -c bark-server_linux_alpine_amd64.sha256
chmod +x bark-server_linux_alpine_amd64
./bark-server_linux_alpine_amd64 --addr 127.0.0.1:8090 --data ./bark-data
```

Install Alpine's `ca-certificates` package for outbound HTTPS/APNs. Use a copy
of your existing data directory when migrating to preserve device registrations.
The build's smoke test does not send a real push notification.

### For Developer

Developers can compile this project by themselves, and the dependencies required for compilation:

- Golang 1.18+
- Go Mod Enabled(env `GO111MODULE=on`)
- Go Mod Proxy Enabled(env `GOPROXY=https://goproxy.cn`)
- [go-task](https://taskfile.dev/installation/) Installed

Run the following command to compile this project:

```sh
# Cross compile all platforms
task

# Compile the specified platform (please refer to Taskfile.yaml)
task linux_amd64
task linux_amd64_v3
```

**Note: The linux amd64 v3 architecture was added in go 1.18, see [https://github.com/golang/go/wiki/MinimumRequirements#amd64](https://github.com/golang/go/wiki/MinimumRequirements#amd64)**

### Use MySQL instead of Bbolt

Just run the server with `-dsn=user:pass@tcp(mysql_host)/bark`, it will use MySQL instead of file database Bbolt

## Others

* [API_V2.md](docs/API_V2.md).
* [MCP.md](docs/MCP.md).

