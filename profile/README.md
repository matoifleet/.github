# MatoiFleet

<img src="../assets/matoi-standard.png" width="72" height="72" alt="MatoiFleet fire brigade standard">

MatoiFleet is a project for managing NixOS computers from a central server. The first release is intended for people who want to run the service themselves. Administrators will be able to adopt an existing installation or prepare a machine from an empty disk.

## Each installation owns its private key

Beacon, Guard and the administrative client each generate a separate private key and self-signed certificate where they run. Each program reuses its identity after restart. Peers can verify a public certificate while the private key stays on its original machine.

The administrative client connects to Beacon over TLS 1.3 with mutual authentication. It can check Beacon's health and create or read computer records. The development branches also support named operators, groups and permissions. Guard can generate its identity locally. Guard enrollment and operating system installation are planned.

## Components

| Repository | Role |
| --- | --- |
| `matoi-beacon` | The server holds computer records and exposes the management API. It will also supply the software and configuration used by each managed computer. |
| `matoictl` | The administrator uses this command to operate Beacon through its API. |
| `matoi-guard` | The agent on each managed computer will retrieve its configuration and software directly from Beacon. |
| `matoi-installer` | The planned live USB will start new installations and support connections with limited bandwidth. |

## Guard's resource budget

Keeping Guard's CPU time and memory use low is a design priority. As Guard gains a resident mode, we plan to measure it at idle, during synchronization and while Beacon is unreachable. Published figures will identify the build, machine, workload and measurement interval.

## The name

A *matoi* was the standard of an Edo firefighting brigade. *Fleet* is the group of computers under management. Beacon is the signal the group can find, and Guard is the agent stationed on each computer. The suffix *ctl* in `matoictl` stands for *control*.

The standard marks MatoiFleet project documentation. Our mascot is a [Shiba Inu wearing a fire brigade headband](../assets/shiba.png).
