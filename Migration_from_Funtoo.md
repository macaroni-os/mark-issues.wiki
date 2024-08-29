# Migrating from Funtoo to MARK

It's quite easy, really.  There are three steps:
1. Edit `/etc/ego.conf` and change the sync_base_url:

  ```
  $ cat /etc/ego.conf
  [global]
  sync_base_url = https://github.com/macaroni-os/{repo}
  ```
2. Delete the old Funtoo `meta-repo` dir:
  ```
  $ sudo rm -rf /var/git/meta-repo
  ```
3. Re-sync your `meta-repo` to the new infrastructure for MARK:
  ```
  $ sudo ego sync
  ```

### Switch upstream for your local `kit-fixups` clone

```
$ git remote set-url upstream https://github.com/macaroni-os/kit-fixups.git
```

All done!

# Setup your LXD/Incus MARK Testing Container

To use the `mark-testing` release you need to have this `ego` version:

```
*  app-admin/ego
      Latest version available: 2.8.8_pre20240817
      Latest version installed: 2.8.8_pre20240817
      Size of files: 381 KiB
      Homepage:      https://github.com/macaroni-os/ego
      Description:   Funtoo's and MARK configuration tool: ego, epro, edoc, boot-update
      License:       GPL-2
```

so you need to install it from `next` branch of the Macaroni Tree.


1. Following the Macaroni [website](https://www.macaronios.org/docs/getting-started/#install-macaroni-lxdincus-containers) configure
the Macaroni LXD/Incus Simplestreams server.

2. Create the container

```
$> incus launch -p default macaroni:funtoo/next-stage3 mark-testing-container
$> # or for LXD
$> lxc launch -p default macaroni:funtoo/next-stage3 mark-testing-container
```
3. Configure the M.A.R.K meta-repo with `next` branch

```
echo "sync_base_url = https://github.com/macaroni-os/{repo}" >> /etc/ego.conf
rm -rf /var/git/meta-repo/
ego sync
```
4. Install new `ego` version:

```
emerge ego --nodeps
```

5. Migrate to `mark-testing` branch

```
sed -i -e 's|^release.*|release = mark-testing|g' /etc/ego.conf 
echo "python_kit_profile = mark" >> /etc/ego.conf
rm -rf /var/git/meta-repo/
ego sync
ego profile build mark
```

:champagne: Now you have your MARK testing container.

When we have a mark-testing stage3 tarball we will prepare a ready to use image.
