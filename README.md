<div align="center">

# Internet Observer IP Updater

**A tiny client that reports a connection's current public IP to the
[Internet Observer](https://github.com/blackburn2601/aws-internet-observer) service.**

![Python](https://img.shields.io/badge/Python-3-3776ab)
![systemd](https://img.shields.io/badge/systemd-service-30d475)

</div>

---

## About

Connections with a dynamic IP address change their public address without notice. This script runs on the
monitored network (a home server, a Raspberry Pi, an office machine), looks up its current public IP every
few minutes and posts it to the observer, which then probes that address from the outside.

It is deliberately small: one script, two dependencies, one systemd unit.

```mermaid
sequenceDiagram
    participant U as ip-updater (monitored network)
    participant L as ifconfig.co / api.ipify.org
    participant O as Internet Observer
    loop every UPDATE_INTERVAL seconds
        U->>L: what is my public IP?
        L-->>U: 203.0.113.7
        U->>O: POST /ip/update {"ip": "203.0.113.7"} + Bearer token
        O-->>U: 200 {"ok": true}
    end
    O->>U: ICMP, TCP 80/443, HTTP checks
```

## How it works

1. Looks up the public IP with `https://ifconfig.co/ip`, falling back to `https://api.ipify.org`.
2. Posts `{"ip": "<address>"}` to the observer with an `Authorization: Bearer` header.
3. Prints one log line per round (`<timestamp> ip: <address> resp: <HTTP status>`), or a notice if the
   address could not be determined, and sleeps.

The observer treats that address as the one to probe, so the two services together answer "is this connection
reachable from the internet right now?".

## Configuration

Settings come from environment variables, or from a `.env` file next to the script.

| Variable | Default | Meaning |
|---|---|---|
| `API_URL` | `https://localhost/api/update-ip` | Update endpoint of the observer |
| `API_TOKEN` | placeholder | Bearer token, must match the observer's `API_TOKEN` |
| `UPDATE_INTERVAL` | `300` | Seconds between updates |

> **Set `API_URL` explicitly.** The observer's endpoint is `/ip/update`, so a typical value is
> `https://observer.example.com/ip/update`. The built-in default does not match it.

## Getting started

```bash
git clone git@github.com:blackburn2601/aws-internet-observer-ip-updater.git
cd aws-internet-observer-ip-updater

python3 -m venv venv
venv/bin/pip install -r requirements.txt

cat > .env <<EOF
API_URL=https://observer.example.com/ip/update
API_TOKEN=the-same-token-as-on-the-observer
UPDATE_INTERVAL=300
EOF

venv/bin/python aws-internet-observer-local.py
```

## Running as a service

`aws-internet-observer.service` is a systemd unit that runs the script in its virtualenv and restarts it
10 seconds after any failure. It expects the project in `/home/administrator/aws-internet-observer-ip-updater`
and runs as the user `administrator`. Adjust `User=`, `WorkingDirectory=` and `ExecStart=` for your machine first.

```bash
sudo cp aws-internet-observer.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now aws-internet-observer.service

journalctl -u aws-internet-observer.service -f
```

The unit sets `PYTHONUNBUFFERED=1`, so log lines show up in the journal immediately. The script loads its own
`.env`, so no `EnvironmentFile=` is needed.

## Project layout

```
aws-internet-observer-local.py   the client loop
aws-internet-observer.service    systemd unit
requirements.txt                 requests, python-dotenv
```

## Tested

I ran the script against a local instance of the observer: after one round, the observer held the machine's
address instead of the value I had set manually. The address in that run is not shown here.

## License

No license has been chosen yet, so all rights are reserved.
