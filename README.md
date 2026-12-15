# narc

![Release Build](https://img.shields.io/github/actions/workflow/status/thomaslaurenson/narc/tag.yml?style=flat&label=release&logo=github) ![Main Build](https://img.shields.io/github/actions/workflow/status/thomaslaurenson/narc/main.yml?style=flat&label=main&logo=github)

![Release Version](https://img.shields.io/github/v/release/thomaslaurenson/narc?style=flat&logo=github) ![Release downloads](https://img.shields.io/github/downloads/thomaslaurenson/narc/total?style=flat&label=downloads&logo=github)

![Go Version](https://img.shields.io/github/go-mod/go-version/thomaslaurenson/narc?style=flat&logo=go) ![Code Coverage](https://img.shields.io/badge/Coverage-78.6%25-blue?style=flat&logo=go)

The Nectar Access Rules Creator, or narc, intercepts OpenStack API traffic to construct least-privilege Access Rules for Application Credentials

## Overview

An OpenStack Application Credential lets software authenticate without a password, and its Access Rules restrict it to the exact API calls it needs. Working out which calls those are is hard, so most users fall back to an unrestricted credential. narc runs your tools through a local proxy, records the OpenStack API calls they make, and writes them as a ready-to-use `access_rules.json`.

narc is released for Linux, macOS and Windows. It records any tool that uses the standard proxy and CA certificate variables, such as the OpenStack CLI, Terraform and the OpenStack SDK for Python. `narc shell` needs a Unix terminal, so on Windows use `narc run`.

## Installation

narc is a single binary. Download one from the [releases page](https://github.com/thomaslaurenson/narc/releases), or use the installer script:

```sh
curl -fsSL https://github.com/thomaslaurenson/narc/releases/latest/download/install.sh | bash
```

On Windows, use the PowerShell installer script:

```powershell
irm https://github.com/thomaslaurenson/narc/releases/latest/download/install.ps1 | iex
```

You can also install with Go:

```sh
go install github.com/thomaslaurenson/narc@latest
```

To build from a clone, which needs the Go version named in `go.mod`, run `make build`. It writes the binary to `dist/narc`.

## Usage

### Record one command

Use this to build the rules for one tool or script. narc runs the command through its proxy, and writes the rules when the command exits:

```sh
narc run -- openstack server list
```

The command's standard output is hidden, and `--show-output` shows it. Its errors always show. Any tool works the same way:

```sh
narc run -- terraform apply
narc run -- python my_openstack_script.py
```

The rules go to `~/.narc/access_rules.json`:

```json
[
    {
        "service": "identity",
        "method": "POST",
        "path": "/v3/auth/tokens"
    },
    {
        "service": "compute",
        "method": "GET",
        "path": "/v2.1/servers/**"
    }
]
```

Pass the file to a new Application Credential to restrict it to those calls:

```sh
openstack application credential create --access-rules ~/.narc/access_rules.json my-app
```

### Record a shell session

Use this to record several commands in a row. `narc shell` starts your shell with the proxy already set up, and records until you type `exit` or press Ctrl-D:

```console
thomas@t1000:~$ narc shell
[*] Proxy listening on http://127.0.0.1:9099

+----------------------------------------+
|      narc is recording this session    |
|      Type 'exit' or Ctrl-D to stop     |
+----------------------------------------+
(narc) thomas@t1000:~$ openstack server list
(narc) thomas@t1000:~$ openstack network list
(narc) thomas@t1000:~$ exit

[*] Shutting down...
[*] Done. 6 unique access rule(s) written to /home/thomas/.narc/access_rules.json
```

The `(narc)` prefix appears in bash, zsh (with or without oh-my-zsh) and fish. Other shells, such as sh and dash, show the banner only. So do prompt frameworks that draw their own prompt, such as Starship, Powerlevel10k, oh-my-posh, Spaceship and Prezto. To show your own indicator there, check `NARC_RECORDING`, which is `1` inside a session.

A `narc shell` cannot start inside another one. Inside a session, use `narc run -- <command>` to record one command on its own.

### Record from another terminal

Use this when narc cannot start the tools itself, such as a tool launched from an editor. narc prints the variables to set, then records until you stop it:

```console
$ narc run --background
[*] Proxy listening on http://127.0.0.1:9099
[*] Running in background with PID 261029
[*] Run the following in your shell:
  export https_proxy='http://127.0.0.1:9099'
  export HTTPS_PROXY='http://127.0.0.1:9099'
  export http_proxy='http://127.0.0.1:9099'
  export HTTP_PROXY='http://127.0.0.1:9099'
  export SSL_CERT_FILE='/home/jdoe/.narc/ca.pem'
  export REQUESTS_CA_BUNDLE='/home/jdoe/.narc/ca.pem'
  export OS_CACERT='/home/jdoe/.narc/ca.pem'
```

Run the exports in the other terminal, then your tools. Press Ctrl-C in narc's terminal, or `kill` the PID it printed, and narc writes the rules. `narc run` and `narc shell` set the same variables for you.

Run `narc --help` for every command and flag.

## Configuration

narc keeps its configuration in `~/.narc/narc.json`, which it creates with defaults on first run:

```json
{
    "proxy_port": 9099,
    "output_file": "/home/jdoe/.narc/access_rules.json",
    "log_file": "/home/jdoe/.narc/unmatched_requests.log"
}
```

`log_file` collects the requests narc could not match to a service in the OpenStack catalog. `--port` overrides `proxy_port` for one run, and `--port 0` picks any free port.

narc reads HTTPS traffic by acting as a local certificate authority. On first run it generates `~/.narc/ca.pem`, valid for 2 years and renewed when it is within 30 days of expiry. The variables above point your tools at it, so nothing needs installing.

## Development

narc needs the Go version named in `go.mod`. `make help` lists every target. Before you push, run everything CI runs:

```sh
make ci
```

## Credits

narc follows [`iamlive`](https://github.com/iann0036/iamlive), which shows AWS users the exact IAM permissions their CLI commands need. narc does the same for OpenStack.

## Disclaimer

narc is an independent project. It is not affiliated with, authorised by or endorsed by the OpenInfra Foundation, the Nectar Research Cloud or the Australian Research Data Commons (ARDC).

OpenStack is a registered trademark of the OpenInfra Foundation. All other trademarks are the property of their respective owners.
