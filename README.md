<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Air-Gapped Cyber Vaulting - Immutable WORM Storage & Ransomware Recovery Banner" width="100%"/>
</p>

# 🛡️ Awesome Air-Gapped Cyber Vaulting

## 🚀 Top Air-Gapped Cyber Vaulting & Immutable Backup Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Air-Gapped Cyber Vaulting, Immutable WORM Storage, Zero-Trust Data Isolation & Ransomware Recovery Vaults*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Air-Gapped Cyber Vaulting**. These solutions isolate critical backups, AI training/model datasets, and recovery configurations behind physical or logical air gaps, enforce Write-Once-Read-Many (WORM) immutability, require multi-party quorum approvals for destructive changes, and validate clean recovery points against ransomware corruption.



**Examples** include Cohesity Cyber Vaulting and Air-Gapped Storage (FortKnox & FortKnox Self-Managed), Rubrik Vault, Dell PowerProtect Cyber Recovery, Commvault Air Gap Protect, Druva, Veeam, Backblaze Object Lock, Wasabi, Object First, and Clumio (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, S3 WORM object-lock vaulting, append-only encrypted backup repositories, ZFS/Btrfs immutable snapshot replication, and air-gapped tape/disk orchestration — ideal for backup architects, cyber resilience engineers, storage administrators, and SecOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global cyber recovery and air-gapped data vaulting market is estimated at **$12B–$16B** in 2027, driven by strict ransomware resilience mandates (DORA, NIS2, SEC) and immutable AI/cloud data protection. The sector is **moderately fragmented**, with enterprise backup incumbents (Dell, Cohesity, Rubrik, Veeam, Commvault) competing alongside specialized cloud-native WORM storage providers (Wasabi, Backblaze) and purpose-built immutable appliances (Object First).

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Dell PowerProtect Cyber Recovery](https://dell.com)** | Enterprise cyber recovery vault combining an automated operational air gap, hardware-enforced retention locks, and CyberSense AI-based content analytics to detect data corruption. | Starting ~$2,500/TB/yr (appliance + CyberSense ELA) | 30-day enterprise PoC / guided evaluation | ~$95B+ annual rev (Dell Technologies) |
| **[Cohesity Cyber Vaulting & Air-Gapped Storage (FortKnox)](https://cohesity.com)** | SaaS and self-managed cyber vaulting solution providing logically and physically isolated immutable copies, DataLock WORM enforcement, quorum access controls, and automated clean-room recovery. | Starting ~$100/TB/mo ($1,200/TB/yr add-on) | 30-day free trial (SaaS FortKnox) | ~$1.7B+ ARR (post-Veritas) |
| **[Veeam Data Cloud Vault](https://veeam.com)** | Fully managed, zero-trust cloud storage service delivering immutable, logically air-gapped backups built on Zero Trust Data Resilience (ZTDR) principles. | Starting $14/TB/mo (Foundation), $4.50/TB/mo (Archive) | 30-day free trial (Veeam Data Cloud) | ~$1.5B+ ARR |
| **[Rubrik Security Cloud (Rubrik Vault)](https://rubrik.com)** | Cloud-hosted, zero-trust cyber vaulting service storing immutable, append-only backup copies in isolated cloud enclaves with AI-driven anomaly detection and clean recovery point identification. | Starting ~$150/TB/mo (enterprise subscription) | 30-day guided PoC / trial | ~$1.3B ARR |
| **[Commvault Air Gap Protect](https://commvault.com)** | Cloud-managed, isolated immutable storage service featuring multi-layered zero-trust access controls, multi-admin authorization, and seamless integration with Cleanroom Recovery. | Starting ~$12/TB/mo (cloud storage tier) | 30-day free trial (Commvault Cloud) | ~$1.2B ARR |
| **[Druva Data Resiliency Cloud](https://druva.com)** | 100% SaaS, air-gapped cyber resilience platform offering immutable cloud backups, envelope encryption, ransomware rollback, and automated quarantine workflows. | Starting $150/TB/mo (servers/VMs) or $3/user/mo | 14-day free trial (no credit card required) | ~$300M+ ARR / $2B valuation |
| **[Wasabi Hot Cloud Storage (Object Lock & Multi-User Auth)](https://wasabi.com)** | High-speed immutable cloud storage offering S3 Object Lock, bucket-level compliance immutability, and multi-user authorization for cyber vault protection. | Starting $7.99/TB/mo (1 TB min, 90-day retention) | 30-day free trial (up to 1 TB, no CC required) | ~$1.1B valuation |
| **[Backblaze B2 Object Lock](https://backblaze.com)** | Cloud object storage supporting S3-compatible WORM Object Lock (Governance and Compliance modes) to prevent premature deletion or modification of critical backup archives. | Starting $6.95/TB/mo (free egress up to 3x storage) | 10 GB free forever | ~$130M ARR (public) |
| **[Clumio (A Commvault Company)](https://clumio.com)** | Air-gapped, immutable cloud backup-as-a-service protecting AWS workloads (S3, DynamoDB, RDS, EC2) inside isolated accounts with rapid granular recovery. | Starting ~$10/TB/mo (AWS S3/DynamoDB backup) | 14-day free trial (AWS Marketplace) | Acquired by Commvault for $47M |
| **[Object First (Ootbi)](https://objectfirst.com)** | Ransomware-proof, out-of-the-box immutable object storage appliance engineered specifically for Veeam backups with zero root access and native S3 Object Lock. | Starting ~$1,500/mo (consumption) or CapEx appliance | 30-day hardware/PoC evaluation | ~$30M+ est. rev (private) |



## 🔓 Open-Source GitHub Projects

- **[MinIO](https://github.com/minio/minio)** [![GitHub stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance open-source S3-compatible object storage supporting strict WORM Object Lock (Compliance & Governance modes), versioning, KMS encryption, and automated site replication for self-hosted cyber vaults.

- **[rclone](https://github.com/rclone/rclone)** [![GitHub stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers)  
  Scripted, pull-based encrypted synchronization and checksum verification between production storage and isolated air-gapped vaults.

- **[Restic](https://github.com/restic/restic)** [![GitHub stars](https://img.shields.io/github/stars/restic/restic?style=social&color=white)](https://github.com/restic/restic/stargazers)  
  Fast, deduplicating, end-to-end encrypted open-source backup tool supporting append-only server mode (`rest-server --append-only`) and S3 Object Lock backends for tamper-proof vaulting.

- **[Ceph (RADOS Gateway)](https://github.com/ceph/ceph)** [![GitHub stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers)  
  Petabyte-scale distributed open-source storage supporting S3 Object Lock and immutable WORM bucket policies.

- **[BorgBackup](https://github.com/borgbackup/borg)** [![GitHub stars](https://img.shields.io/github/stars/borgbackup/borg?style=social&color=white)](https://github.com/borgbackup/borg/stargazers)  
  Deduplicating, authenticated, and encrypted open-source backup program supporting server-side append-only repositories (`--append-only`) to neutralize ransomware deletion attempts.

- **[OpenZFS](https://github.com/openzfs/zfs)** [![GitHub stars](https://img.shields.io/github/stars/openzfs/zfs?style=social&color=white)](https://github.com/openzfs/zfs/stargazers)  
  Open-source copy-on-write filesystem enabling read-only, immutable snapshot retention (`zfs hold`) and scheduled pull-based air-gap replication.

- **[Kopia](https://github.com/kopia/kopia)** [![GitHub stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers)  
  Cross-platform open-source backup and snapshot tool offering client-side encryption, content-addressable deduplication, retention policies, and S3 Object Lock immutability support.

- **[Velero](https://github.com/vmware-tanzu/velero)** [![GitHub stars](https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white)](https://github.com/vmware-tanzu/velero/stargazers)  
  CNCF open-source Kubernetes backup and disaster recovery tool supporting scheduled cluster/PV snapshots into WORM-locked S3 object storage vaults.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source KMS key management, unseal quorum controls, and cryptographic key isolation separate from backup storage.

- **[ClamAV](https://github.com/Cisco-Talos/clamav)** [![GitHub stars](https://img.shields.io/github/stars/Cisco-Talos/clamav?style=social&color=white)](https://github.com/Cisco-Talos/clamav/stargazers)  
  Automated offline malware scanning of mounted backup snapshots inside air-gapped recovery staging zones.

- **[Duplicacy](https://github.com/gilbertchen/duplicacy)** [![GitHub stars](https://img.shields.io/github/stars/gilbertchen/duplicacy?style=social&color=white)](https://github.com/gilbertchen/duplicacy/stargazers)  
  Lock-free deduplicating open-source cloud backup tool supporting client-side encryption, S3 Object Lock, and multi-destination replication to isolated storage targets.

- **[pgBackRest](https://github.com/pgbackrest/pgbackrest)** [![GitHub stars](https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white)](https://github.com/pgbackrest/pgbackrest/stargazers)  
  Reliable open-source PostgreSQL backup and restore engine supporting encrypted repositories, multi-repo replication, and S3 Object Lock immutability.

- **[Btrbk](https://github.com/digint/btrbk)** [![GitHub stars](https://img.shields.io/github/stars/digint/btrbk?style=social&color=white)](https://github.com/digint/btrbk/stargazers)  
  Automated read-only Btrfs snapshot creation and pull-based SSH backup transfers to isolated vault servers.

- **[Rustic](https://github.com/rustic-rs/rustic)** [![GitHub stars](https://img.shields.io/github/stars/rustic-rs/rustic?style=social&color=white)](https://github.com/rustic-rs/rustic/stargazers)  
  Fast, Rust-based open-source encrypted backup engine compatible with the Restic repository format and supporting cold-storage/air-gapped media workflows and S3 Object Lock.

- **[Barman (Backup and Recovery Manager for PostgreSQL)](https://github.com/EnterpriseDB/barman)** [![GitHub stars](https://img.shields.io/github/stars/EnterpriseDB/barman?style=social&color=white)](https://github.com/EnterpriseDB/barman/stargazers)  
  Open-source disaster recovery and point-in-time recovery (PITR) vaulting tool for PostgreSQL enabling remote WAL archiving and isolated geo-redundant backup repositories.

- **[ZFS Replication (`zrepl`)](https://github.com/zrepl/zrepl)** [![GitHub stars](https://img.shields.io/github/stars/zrepl/zrepl?style=social&color=white)](https://github.com/zrepl/zrepl/stargazers)  
  Modern open-source ZFS dataset replication daemon supporting pull-mode architectures where an isolated vault server pulls snapshots from production without exposing vault credentials.

- **[Restic REST Server](https://github.com/restic/rest-server)** [![GitHub stars](https://img.shields.io/github/stars/restic/rest-server?style=social&color=white)](https://github.com/restic/rest-server/stargazers)  
  Lightweight open-source HTTP backup server featuring a strict append-only mode that prevents compromised client hosts from deleting or altering historical backup snapshots.

- **[Bareos](https://github.com/bareos/bareos)** [![GitHub stars](https://img.shields.io/github/stars/bareos/bareos?style=social&color=white)](https://github.com/bareos/bareos/stargazers)  
  Open-source cross-network backup, archiving, and recovery software featuring native LTO hardware tape encryption, WORM media support, and offline air-gapped vaulting.

- **[Proxmox Backup Server](https://github.com/proxmox/proxmox-backup)** [![GitHub stars](https://img.shields.io/github/stars/proxmox/proxmox-backup?style=social&color=white)](https://github.com/proxmox/proxmox-backup/stargazers)  
  Enterprise-grade open-source backup solution featuring incremental deduplicated backups, client-side encryption, datastore sync across isolated remote vaults, and immutable namespace controls.

**Frameworks for building custom systems**: Combine **MinIO (S3 Object Lock)** or **OpenZFS + Syncoid** (immutable storage & pull-based replication) with **Restic / Kopia** (client-side encrypted deduplication), **OpenBao** (quorum-protected KMS keys), and **ClamAV** (pre-restore malware validation) for a complete self-hosted air-gapped cyber vault.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- True cyber vaulting requires a **pull-based** replication architecture (so production hosts never hold write/delete credentials to the vault), hardware- or compliance-enforced WORM locks, separate identity/KMS domains, and regular recovery drills.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Air-Gapped-Cyber-Vaulting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Air-Gapped-Cyber-Vaulting&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Air-Gapped Cyber Vaulting**! If you found this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing 🔗** the repository with your team and community.

☕ **[Sponsor / Buy me a coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**
