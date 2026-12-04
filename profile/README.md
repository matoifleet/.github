# MatoiFleet

<img src="../assets/matoi-standard.png" width="72" height="72" alt="MatoiFleet fire brigade standard">

MatoiFleet is a project for managing NixOS computers from a central server. The first release is intended for people who want to run the service themselves. Administrators will be able to adopt an existing installation or prepare a machine from an empty disk.

## Each installation owns its private key

Beacon, Guard and the administrative client each generate a separate private key and self-signed certificate where they run. Each program reuses its identity after restart. Peers can verify a public certificate while the private key stays on its original machine.

The administrative client uses mutual TLS to check Beacon’s health and manage computer records. The development branches also support named operators, groups and permissions.

## Hybrid key exchange

On the development branches, the administrative client and Beacon require TLS 1.3 with `X25519MLKEM768` for their connection. Beacon requires the same group when connecting to PostgreSQL. It combines X25519 with ML-KEM-768 to protect the confidentiality of recorded traffic against future attacks. A peer offering only a classical key exchange cannot connect. New installations of Beacon, Guard and the CLI generate local ML-DSA-65 keys and use them to sign their certificates. Upgrades keep previously enrolled identities and their fingerprints. Guard enrollment and the live installer will use the transport policy as their network connections are developed. [ML-KEM standard](https://csrc.nist.gov/pubs/fips/203/final)

## Components

| Repository | Role |
| --- | --- |
| `matoi-beacon` | The server holds computer records and exposes the management API. It will also supply the software and configuration used by each managed computer. |
| `matoictl` | The administrator uses this command to operate Beacon through its API. |
| `matoi-guard` | The agent on each managed computer will retrieve its configuration and software directly from Beacon. |
| `matoi-installer` | The planned live USB will start new installations and support connections with limited bandwidth. |

## Guard's resource budget

Guard’s NixOS module installs the agent and generates its identity once on the target machine. Later builds that keep the module enabled reuse that identity from persistent storage. Its initialization service exits when it finishes.

Keeping Guard's CPU time and memory use low is a design priority. As Guard gains a resident mode, we plan to measure it at idle, during synchronization and while Beacon is unreachable. Published figures will identify the build, machine, workload and measurement interval.

## The name

A *matoi* was the standard of an Edo firefighting brigade. *Fleet* is the group of computers under management. Beacon is the signal the group can find, and Guard is the agent stationed on each computer. The suffix *ctl* in `matoictl` stands for *control*.

The standard marks MatoiFleet project documentation. Our mascot is a [Shiba Inu wearing a fire brigade headband](../assets/shiba.png).
