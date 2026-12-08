# ansible-kubernetes-cluster-provisioning

Installs the services the cluster needs before Flux can manage it, then bootstraps Flux against
[homelab-ops](https://github.com/ryanheyser/homelab-ops). Run it after
[cluster creation](../ansible-kubernetes-cluster-creation/). See the [repository README](../README.md) for
prerequisites and secrets handling.

## What the playbook does

1. Preflight: checks for `~/.kube/config`, the age key at `~/.config/sops/age/keys.txt`, and the `sops`, `helm`,
   `kubectl` and `flux` binaries.
2. Installs Reflector and creates the Docker Hub registry credential Secrets.
3. Installs MetalLB and creates its **IPv4** bootstrap pools, BFD profile, BGP peer and advertisement
   ([tasks/metallb.yml](tasks/metallb.yml)), then the CoreDNS LoadBalancer. These objects are created only if they
   are missing: Flux (homelab-ops `network-system/metallb`) owns them afterwards and adds the IPv6 ranges, and a
   re-run never overwrites that.
4. Installs the Traefik CRDs, the NFS storage provisioners, and Vault.
5. Initializes and unseals Vault, then seeds its KV store from `secrets/vault-initial-secrets.sops.yaml.enc`
   ([tasks/vault-initialize.yml](tasks/vault-initialize.yml)).
6. Installs External Secrets, cert-manager, and bootstraps Flux on `ryanheyser/homelab-ops` (`main`).

Every Kubernetes task runs from localhost against `~/.kube/config`.

## Secrets

| File | Contents |
| --- | --- |
| `secrets/docker.sops.yaml.enc` | Docker Hub credentials (`docker_user`, `docker_token`, `docker_email`) |
| `secrets/github.sops.yaml.enc` | `GITHUB_TOKEN` for `flux bootstrap github` (needs admin on `homelab-ops`) |
| `secrets/vault-initial-secrets.sops.yaml.enc` | Values seeded into Vault for homelab-ops `ExternalSecret`s |
| `secrets/vault-operator-init-secret.key.enc` | Vault init output (unseal keys, root token) |

To add a value to Vault, add a key to `vault-initial-secrets` with `sops` and a matching task in
`tasks/vault-initialize.yml`. Optional values are guarded with `is defined` so a missing key skips the task, as
`network_system_cloudflare_ddns_cloudflare_api_token` (Vault `cloudflare-api-token` / `ddns-token`) does.

### Planned workload re-enablement

Populate these top-level keys in `secrets/vault-initial-secrets.sops.yaml.enc` for the workloads paused until the
cluster rebuild:

- **Ownfoil admin:** keys `default_ownfoil_ownfoilAdminSecret_adminName` and
  `default_ownfoil_ownfoilAdminSecret_adminPassword` seed `ownfoil-admin-secret`
  (`admin-name`, `admin-password`).
- **Ownfoil user:** keys `default_ownfoil_ownfoilUserSecret_guestName` and
  `default_ownfoil_ownfoilUserSecret_guestPassword` seed `ownfoil-user-secret`
  (`guest-name`, `guest-password`).
- **Cloudflare DDNS and External-DNS:** `network_system_cloudflare_ddns_cloudflare_api_token` seeds
  `cloudflare-api-token` (`ddns-token`), shared by both workloads.
- **External-DNS:** `network_system_cloudflare_ddns_cloudflare_zoneid` seeds `cloudflare-zone-id` (`zone-id`).
- **Blocky / Valkey:** `network_system_blocky_valkeyAuth_valkeyPassword` seeds `blocky-valkey-secret`
  (`valkeyPassword`).
- **IPv6 networking:** no Vault input; MetalLB IPv6 pools/BGP, prefix sync, and dual-stack VIPs for AdGuard,
  Traefik, qBittorrent, and Seedbox.

The Cloudflare API-token and zone-ID seed tasks already exist; Ownfoil and Valkey are seeded by the matching tasks in
`vault-initialize.yml`. The prefix-sync CronJob creates the `cluster-ipv6-prefix` ConfigMap needed for IPv6 restoration,
so it is not an encrypted Vault input.

### RomM

Add these top-level keys to `secrets/vault-initial-secrets.sops.yaml.enc` with `sops` to seed Vault's `rommConfig`
entry. The task skips unless all five required values are present.

| Encrypted-file key | Vault property |
| --- | --- |
| `default_romm_rommConfig_databasePassword` | `databasePassword` |
| `default_romm_rommConfig_authSecretKey` | `authSecretKey` |
| `default_romm_rommConfig_oidcClientId` | `oidcClientId` |
| `default_romm_rommConfig_oidcClientSecret` | `oidcClientSecret` |
| `default_romm_rommConfig_valkeyPassword` | `valkeyPassword` |

The same task also seeds these optional metadata-provider properties. If an encrypted-file key is omitted, its Vault
property is initialized to an empty string. Add the actual provider credentials to the encrypted file with `sops`
to keep them across Vault rebuilds; do not commit a decrypted copy.

- `default_romm_rommConfig_igdbClientId` -> `igdbClientId`
- `default_romm_rommConfig_igdbClientSecret` -> `igdbClientSecret`
- `default_romm_rommConfig_mobyGamesApiKey` -> `mobyGamesApiKey`
- `default_romm_rommConfig_screenScraperUser` -> `screenScraperUser`
- `default_romm_rommConfig_screenScraperPassword` -> `screenScraperPassword`
- `default_romm_rommConfig_steamGridDbApiKey` -> `steamGridDbApiKey`
- `default_romm_rommConfig_retroAchievementsApiKey` -> `retroAchievementsApiKey`

On a cluster that is already running, this playbook does not re-seed Vault: write the new value with `vault kv put`
yourself.

### Native OIDC applications

Add these top-level keys to `secrets/vault-initial-secrets.sops.yaml.enc` with `sops`. The matching
`vault-initialize.yml` tasks skip an app until every listed value is non-empty. Client IDs and secrets must be copied
from their Authentik providers; do not put their values in Git.

- **Audiobookshelf:** Vault path `audiobookshelfOidc` (`clientId`, `clientSecret`); keys
  `default_audiobookshelf_oidc_client_id` and `default_audiobookshelf_oidc_client_secret`.
- **Grimmory:** Vault path `grimmoryOidc` (`clientId`); key `default_grimmory_oidc_client_id`.
  This is a public PKCE client and has no client secret.
- **Homepage:** Vault path `homepageOidc` (`clientId`, `clientSecret`, `authSecret`); keys
  `default_homepage_oidc_client_id`, `default_homepage_oidc_client_secret`, and
  `default_homepage_oidc_auth_secret`.
- **Immich:** Vault path `immichOidc` (`clientId`, `clientSecret`); keys
  `default_immich_oidc_client_id` and `default_immich_oidc_client_secret`.
- **Linkwarden:** Vault path `linkwardenOidc` (`clientId`, `clientSecret`); keys
  `default_linkwarden_oidc_client_id` and `default_linkwarden_oidc_client_secret`.
- **Shelfmark:** Vault path `shelfmarkOidc` (`clientId`, `clientSecret`); keys
  `default_shelfmark_oidc_client_id` and `default_shelfmark_oidc_client_secret`.

Homepage's `authSecret` is a separate random value of at least 32 characters. The Homepage and Linkwarden
ExternalSecrets consume their Vault entries; the other apps use their entries for the manual admin-UI setup documented
in homelab-ops. On an already running cluster, seed these paths with the established `vault kv put` workflow after
merging this change; bootstrap tasks do not automatically re-seed an existing Vault.

## Run

```bash
./scripts/bootstrap-ansible.sh
ansible-lint --exclude=secrets/
ansible-playbook playbook.yml -i inventory.yml --check --ask-vault-pass --ask-become-pass
ansible-playbook playbook.yml -i inventory.yml --ask-vault-pass --ask-become-pass
```

`scripts/bootstrap-ansible.sh` installs the collections from [requirements.yml](requirements.yml). In CI, run
`ansible-galaxy collection install -r requirements.yml` instead.
