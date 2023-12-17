This helpful guide was written by @Err2101 and originates from a Discussion on this repository:

https://github.com/ubergeek77/Lemmy-Easy-Deploy/discussions/83

---

This guide means to outline the basic process of migrating a Lemmy-Easy-Deploy deployment to a different host. 

Before following this guide, be sure the following is ready:
* Docker installed on the new host: https://docs.docker.com/engine/install/#server
* A way to move files between the two servers.
  * The below contains a way to do so via rsync over LAN, but WinSCP or some other method can be used if there isn't a direct connection between the two.


On the old host:
---

**Moving Volumes:**

Stop the lemmy easy deploy containers using deploy.sh in the Lemmy-Easy-Deploy directory:

```
./deploy.sh -s
```

It is recommend to use rsync when moving this data in case something happens during the copy and the process is restarted. Consider compressing this data if there is an excess amount:

```
rsync -arzvh /var/lib/docker/volumes/lemmy* user@newhostip:/var/lib/docker/volumes/
```

**Moving Lemmy-Easy-Deploy data:**

Before moving, update Lemmy-Easy-Deploy to the newest version:

```
# cd into your Lemmy-Easy-Deploy directory
cd ./path/to/Lemmy-Easy-Deploy

# use git-pull:
git pull Lemmy-Easy-Deploy
```

Copy the entire Lemmy-Easy-Deploy directory via `rsync` or `scp` to the new host:

```
rsync -arzvh Lemmy-Easy-Deploy/* user@newhostip:/path/Lemmy-Easy-Deploy/
```

**On the new host:**

* Ensure that the `live` directory in the `Lemmy-Easy-Deploy` directory is moved over from the old server properly and contains the same files. 
* Run `./deploy.sh` in the `Lemmy-Easy-Deploy` directory. 
  * The script will begin to deploy the docker containers for Lemmy. 
* The following warnings may appear. They are caused by copying the volume data to the new host manually and not creating them through docker compose. They can be ignored:

```
Warning: No resource found to remove for project "lemmy-easy-deploy".
WARN[0000] volume "lemmy-easy-deploy_pictrs_data" already exists but was not created by Docker Compose. Use external: true to use an existing volume
WARN[0000] volume "lemmy-easy-deploy_postgres_data" already exists but was not created by Docker Compose. Use external: true to use an existing volume
WARN[0000] volume "lemmy-easy-deploy_caddy_data" already exists but was not created by Docker Compose. Use external: true to use an existing volume
WARN[0000] volume "lemmy-easy-deploy_caddy_config" already exists but was not created by Docker Compose. Use external: true to use an existing volume
```

Once the startup is complete, the following error may also appear on the main webpage. This is normal as Lemmy is upgrading. Wait 10-15 minutes (do not restart or shut down any containers!) and the upgrade will complete and the normal Lemmy webpage will be displayed!

![image](https://github.com/ubergeek77/Lemmy-Easy-Deploy/assets/132849276/e633f5d6-c6ce-4b86-8e05-6d89866c0dba)

This should be everything needed to migrate Lemmy-Easy-Deploy to a new host!