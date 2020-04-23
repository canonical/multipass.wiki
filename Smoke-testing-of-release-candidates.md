Before launching a release, we should try to perform at least these tests.

## In all platforms

### Primary instance

Before installing, check the primary instance is created and `Home` mounted.
```console
$ multipass start
$ multipass exec primary ls Home
Documents ...
```
Repeat after upgrading:
```console
$ multipass start
$ multipass exec primary ls Home
Documents ...
$ multipass delete -p primary
$ multipass start
$ multipass exec primary ls Home
Documents ...
```

### Cross-version VM handling

Before installing the new snap, create three virtual machines.

```
multipass launch -n vm1 xenial
multipass launch -n vm2 xenial
multipass launch -n vm3 xenial
```

Mount one folder on each one of them.

```
multipass mount local-folder vm1:test-dir
multipass mount local-folder vm2:test-dir
multipass mount local-folder vm3:test-dir
```

Stop one of them and suspend another one.

```
multipass stop vm1
multipass suspend vm2
```

Then, refresh the snap.
```
sudo snap refresh multipass --channel candidate --classic
```
(don’t use `--classic` if the candidate is a strict snap).
`multipass version` should answer the new installed version.

See if the three VM's are in the state left by the old version of multipass.
`multipass list` should show something like
```
Name                    State             IPv4             Image
vm1                     Stopped           --               Ubuntu 16.04 LTS
vm2                     Suspended         --               Ubuntu 16.04 LTS
vm3                     Running           10.89.74.88      Ubuntu 16.04 LTS
```

Start again the stopped and suspended VM's.
```
multipass start vm1
multipass start vm2
```

Check that the mounts are still there, either with info and in the shell.
`multipass info vm1` should show something like
```
Name:           vm1
State:          Running
IPv4:           10.89.74.68
Release:        Ubuntu 16.04.6 LTS
Image hash:     4fdec6a01294 (Ubuntu 16.04 LTS)
Load:           0.38 0.14 0.05
Disk usage:     898.7M out of 4.8G
Memory usage:   60.9M out of 992.0M
Mounts:         /home/user/local-folder => test-dir
                    UID map: 1000:default
                    GID map: 1000:default
```
(repeat this check for `vm2` and `vm3`).

As a second mount check, one can go into the shell and look for the mounts from inside.
`multipass shell vm1` should give access to the VM's shell, and one can execute `mount` there to see if there is some line like this in the output:
```
:/home/user/local-folder on /home/ubuntu/test-dir type fuse.sshfs (rw,nosuid,nodev,relatime,user_id=0,group_id=0,allow_other)
```
(repeat this check for `vm2` and `vm3`).

Unmount one file system with `multipass umount vm1:test-dir` and check, using the commands above, that it was indeed unmounted from the VM.

Stop and delete some machine with `multipass stop vm1` and `multipass delete vm1`.
`multipass list` should show now a line like
```
vm1                     Deleted           --               Not Available
```
for vm1. Purge the machine with `multipass purge vm1` and `multipass list` should not give information for vm1 anymore, because it was removed.

### New version tests
Launch a new machine with `multipass launch -n vm4 xenial`, and issue some commands on it and on the remaining machines. Then stop, delete and purge `vm4` as done with `vm1` above.

## Linux-specific tests

Check that the GUI commands work.

## Mac-specific tests

## Windows-specific tests
