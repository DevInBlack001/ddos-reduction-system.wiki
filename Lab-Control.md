# Lab Control

A local web console for running the lab without typing commands. It runs the lab
scripts, starts and stops the lab VMs, and shows the results.

## Start

```bash
scripts/labctl.sh
```

Open the link it prints, for example `http://127.0.0.1:8765/?token=...`. The
console listens on this machine only. Set `LABCTL_PORT` to use another port. The
link holds a new token each time you start it.

## Pages

| Page | Use it to |
|-|-|
| Overview | See machines online, tools ready, what is running, the last run |
| Machines | Start, stop, snapshot, restore or force stop a VM |
| Playbooks | Run a lab script from a card |
| Results | Open a past run, see its tables and charts, compare two runs |
| Settings | Check tools, test connections, edit the lab settings |

## VM backends

libvirt, VirtualBox, VMware and QEMU. Define each machine in `lab/lab.conf`, or leave it out and the libvirt VMs on this host are listed.
`lab/lab.conf.example` has one block per backend.

## More

The full reference, including how to add a playbook, is in the repository at
`docs/labctl.md`.
