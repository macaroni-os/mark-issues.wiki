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