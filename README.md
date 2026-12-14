<h2 align="center">
  <a href=#><img src="https://raw.githubusercontent.com/armbian/.github/master/profile/logosmall.png" alt="Armbian logo"></a>
  <br><br>
</h2>

# Armbian Distribution

## Purpose of This Repository

This repository hosts **ready-to-use Armbian-based OS images** — known as **Armbian Appliances** — that ship with selected open-source applications preinstalled and preconfigured. It also serves as the GitHub Releases host from which those appliance images are distributed.

## What Are Armbian Appliances?

Each appliance image turns a supported single board computer (SBC) into a dedicated solution, such as:

- **Home automation hubs** (e.g. Home Assistant, openHAB)
- **Network-attached storage (NAS)** servers (e.g. OpenMediaVault)
- **Security auditing platforms** (e.g. Kali Linux tools on Armbian)

Compared to traditional application-specific OS builds, Armbian Appliances:

- Support a **wider range of hardware** beyond Raspberry Pi or x86
- Allow **running multiple services** alongside the main application
- Provide **full access to the underlying Linux system**
- Are reproducible using the [Armbian build framework](https://github.com/armbian/build)

Finished appliance images are published on [armbian.com/download](https://www.armbian.com/download).

## Releases

Appliance images built for this project are distributed through GitHub Releases attached to this repository. To keep the download area manageable, only the most recent few full releases and pre-releases are retained; older ones are pruned automatically on a daily schedule.

Release pruning is driven by a scheduled GitHub Actions workflow that uses the GitHub CLI (`gh`) and `jq` to list releases, sort them by `published_at`, and delete all but the most recent entries. The cleanup job is gated to the `armbian` organization, so forks will never delete their own releases.

## Continuous Integration

Automation for this repository runs on GitHub Actions (workflow definitions live under `.github/workflows/`, written in YAML with Bash `run:` steps). For a live overview of workflow runs and their status, see:

- [Armbian CI overview for `distribution`](https://actions.armbian.com/?repo=distribution)

## Repository Layout

```text
.
├── .github/
│   └── workflows/     # GitHub Actions workflows (release housekeeping)
└── README.md
```

## Related Resources

- Armbian website: [armbian.com](https://www.armbian.com)
- Documentation: [docs.armbian.com](https://docs.armbian.com)
- Build framework: [github.com/armbian/build](https://github.com/armbian/build)
- Downloads: [armbian.com/download](https://www.armbian.com/download)
