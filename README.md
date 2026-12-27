# dinit-void

Void Linux booted by [dinit](https://github.com/davmac314/dinit): early boot, shutdown and the
service files for Void's daemons. dinit can take the place of runit, or boot from a second boot entry
next to it.

It does what runit's stage 1 and 3 do on Void, with the same configuration: `/etc/rc.conf`
(`KEYMAP`, `FONT`, `TTYS`, `HARDWARECLOCK`, `TIMEZONE`, `CGROUP_MODE`), `/etc/hostname`, `/etc/fstab`,
`/etc/crypttab`, `modules-load.d`, `sysctl.d`, `/etc/rc.local` and `/etc/rc.shutdown`.

## Boot

Each step is a dinit service (`/usr/lib/dinit.d`) running a short script (`/usr/lib/dinit`):

```
pseudofs ─ static-devnodes ─ modules ─ udevd ─ udev-trigger ─ udev-settle ─ console, hwclock
root-ro ─ storage (RAID, btrfs, LVM, crypttab, ZFS) ─ fsck ─ root-rw ─ filesystems
filesystems ─ swap, misc (utmp, machine-id, hostname, loopback, timezone), random-seed, sysctl, cleanup
rcboot (all of the above, then /etc/rc.local)
├─ pre-network.target ─ network.target ─ network-online
└─ loginready (gettys, display managers)
boot = rcboot + loginready + network.target + everything linked in /etc/dinit.d/boot.d
```

A failing step makes dinit offer `recovery` (`sulogin`). Enable a service with
`ln -s ../<name> /etc/dinit.d/boot.d/`. Daemon services in `/etc/dinit.d` depend on `rcboot`; network
daemons on `pre-network.target`, before `network.target`; display managers on `loginready`.
Void's `turnstile` package owns `/etc/dinit.d/turnstiled`, written for Chimera's `local.target` and
`login.target`; images that use it replace it with one that depends on `elogind` and starts before
`loginready`, so it accepts PAM sessions before GDM or a getty logs anyone in. User services linked
in `/usr/lib/dinit.d/user/boot.d` start with each user's dinit.

At shutdown dinit stops the services and kills what is left, then `/usr/lib/dinit/shutdown-hook`
runs `/etc/rc.shutdown`, saves the random seed and the clock, writes wtmp, unmounts and closes LVM
and dm-crypt, in Void's order.

## Install

On a Void system that runs runit:

```sh
sudo xbps-install -S base-devel pkg-config dbus-devel dinit
make
sudo make install install-alongside
```

This changes nothing that runit uses. It adds `/usr/lib/dinit`, `/usr/lib/dinit.d`, `/etc/dinit.d`,
helpers in `/usr/libexec`, and `/etc/profile.d/editor.sh`, which makes `nano` the editor when `EDITOR`
is not set. `make check` checks the scripts and the service graph; it needs `shellcheck` and `dinit`.

No service is enabled yet, not even a login prompt. Link what you need, for example:

```sh
sudo ln -s ../agetty-tty1 /etc/dinit.d/boot.d/
sudo ln -s ../dhcpcd /etc/dinit.d/boot.d/          # or ../NetworkManager
```

**Next to runit.** Start with this one. Add `init=/usr/libexec/dinit-alongside-init` to the kernel
command line, for one boot in the boot loader's editor or in a second boot entry. For that boot only,
`shutdown`, `halt`, `poweroff` and `reboot` are dinit's. To go back to runit, boot without the option.

**In place of runit.** Once the above boots and lets you log in:

```sh
sudo make install-init
sudo runit-init 6          # reboot; the reboot command already belongs to dinit
```

This replaces `init`, `shutdown`, `halt`, `poweroff` and `reboot` in `/usr/bin`, which belong to the
`runit-void` package, and adds `soft-reboot`. An update of `runit-void` puts runit's back.

To go back to runit:

```sh
sudo xbps-install -f runit-void
sudo rm /usr/bin/soft-reboot
sudo dinit-reboot          # the reboot command already belongs to runit
```

If dinit does not boot, add `init=/usr/bin/runit-init` to the kernel command line and do the same,
with `sudo reboot` at the end. The services enabled for runit in `/var/service` were never touched.

## Where it comes from

- The steps and their order: void-runit's `core-services` and `shutdown.d` (public domain); each
  script names its source. `seedrng.c`, `halt.c`, `crypt.awk` and `modules-load` are void-runit's.
- The service style (`boot` with `waits-for.d`, `rcboot`, `loginready`, `recovery`, `single`, the
  console and interruptible fsck options): dinit's example boot, as KaOS ships it (Apache-2.0).
- `network-online`: noid-dinit's port of OpenRC's net-online (BSD-2-Clause, `LICENSES/BSD-2-Clause-OpenRC`).
- `dbus-wait-for` and the cgroup v2 controller setup: q66 (BSD-2-Clause), from Chimera Linux.
- The daemon services and their helpers in `void/`: ours, BSD-2-Clause (`LICENSES/BSD-2-Clause-Artix`
  has the text they were first published under).

Nothing is fetched from another project at build or run time.
