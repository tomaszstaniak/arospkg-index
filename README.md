# AROS Packages

The signed apkg 0.9 channels of the catalogue in this repository, one per
AROS target. They are generated from the same reviewed manifests as
`index-v3.json` on `main`, by the publish workflow, and nothing else writes
this branch.

| Target | Endpoint | Channel id |
|---|---|---|
| aarch64-aros-v1-raspi | `https://raw.githubusercontent.com/tomaszstaniak/arospkg-index/channel/aarch64-aros-v1-raspi/` | `5d44a62bbfc63494fbf5b8bc488439f9` |
| i386-aros-v0-native | `https://raw.githubusercontent.com/tomaszstaniak/arospkg-index/channel/i386-aros-v0-native/` | `8ae8d6d0bcfed28a6460bf6ce549525b` |
| x86_64-aros-v1-native | `https://raw.githubusercontent.com/tomaszstaniak/arospkg-index/channel/x86_64-aros-v1-native/` | `091dcba5ce29888f9f28970319dac1df` |
| x86_64-aros-v11-native | `https://raw.githubusercontent.com/tomaszstaniak/arospkg-index/channel/x86_64-aros-v11-native/` | `1ad43a220c710b67ae08b208565ee4c4` |

## Testing and Experimental releases

None at the moment: every package here is a stable release.

`<target>/current` names the list of stable releases, for apkg 1.0.
`<target>/current-1.1` names the full list and is what apkg 1.1 and later
read, at the same address and under the same channel id. The two are the same
snapshot while there is no testing or experimental release.

## What else is here

`policy.json` is the trust policy a root starts with: the applications
authority `fe83988c3db200517210a82e2ff40055`, the system authority
`7321350c9d455e36f08f2ee464247a04` (the only one with the `system`
permission, for system packages a maintainer reviewed) and the channel keys.
`policy-apps.json` is the same without the system authority.

No package archive is stored here. apkg 0.9 downloads the author's own ZIP
or LHA archive from the address in the catalogue and writes the signed
archive again from it and the files in `<target>/upstream/<sha256>/`, then
checks it against the signed channel entry before installing anything.
