# OrderJig plugin releases

Built plugin ZIPs and the index that OrderJig reads to offer updates. This repository is written by a GitHub Action in the
private source repository on every change to its main branch; don't edit it by hand. Only each plugin's current version is kept.

`index.json` lists, for each plugin, its version, the plugin API level it needs, the oldest OrderJig build it works with
(`min_host`, when it says), its ZIP's file name (in this folder) and the ZIP's SHA-256. The list is signed (Ed25519, `signature`
over `plugins` and `signed_at`), and OrderJig installs an update only when the signature and the download's checksum are right.
