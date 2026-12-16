# OrderJig plugin releases

Built plugin ZIPs and the index that OrderJig reads to offer updates. This repository is written by a GitHub Action in the
private source repository on every change to its main branch; don't edit it by hand. Only each plugin's current version is kept.

`index.json` lists, for each plugin, its version, the plugin API level it needs, its ZIP's file name (in this folder) and the ZIP's
SHA-256. OrderJig installs an update only when the download matches that checksum.
