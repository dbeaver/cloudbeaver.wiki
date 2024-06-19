<!-- META products: [CE, EE, AWS, TE] -->

By default CloudBeaver keeps all data on disk in a volume `/opt/cloudbeaver/workspace`. By default this volume mounted to host machine folder `/var/cloudbeaver/workspace` or `/var/cloudbeaver-ee/workspace`.

It makes sense to backup this directly from time time and also before product version upgrade.  
To archive entire workspace run
```sh
tar czvf backup.tgz /var/cloudbeaver/workspace
```
or
```sh
tar czvf backup.tgz /var/cloudbeaver-ee/workspace
```

then move `backup.tgz` to a safe place.

Note: if your server has high load it makes sense to stop it before making a backup. Just run `docker stop cloudbeaver-ee` before backup and `docker start cloudbeaver-ee` after.  