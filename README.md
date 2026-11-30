<h2 align="center">
  <a href=#><img src="https://raw.githubusercontent.com/armbian/.github/master/profile/logosmall.png" alt="Armbian logo"></a>
  <br><br>
</h2>

# Armbian Distribution

## Purpose of This Repository

This repository hosts **ready-to-use Armbian-based OS images** — known as **Armbian Appliances** — that bundle selected open-source applications preconfigured on top of the Armbian base system. The repository itself is primarily used to publish and distribute these images through GitHub Releases.

## What Are Armbian Appliances?

Each appliance image transforms a supported single board computer (SBC) into a dedicated solution, such as:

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

Appliance images built for this project are distributed through GitHub Releases attached to this repository. To keep the download area manageable, only the most recent few full releases and pre-releases are retained; older ones are pruned automatically on a daily schedule, ordered by their actual publish date.

The pruning job uses the GitHub CLI (`gh`) together with `jq` to enumerate releases, sort them by `published_at`, and delete everything beyond the newest retained entries. It only runs inside the `armbian` organisation, so forks of this repository will never have their releases removed.

## Continuous Integration

Automation for this repository is implemented as GitHub Actions workflows (YAML). For a live overview of workflow runs and their status, see:

- [Armbian CI overview for `distribution`](https://actions.armbian.com/?repo=distribution)

## Related Resources

- Armbian website: [armbian.com](https://www.armbian.com)
- Documentation: [docs.armbian.com](https://docs.armbian.com)
- Build framework: [github.com/armbian/build](https://github.com/armbian/build)
- Downloads: [armbian.com/download](https://www.armbian.com/download)
