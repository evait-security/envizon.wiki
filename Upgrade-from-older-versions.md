We highly recommend using the latest version of envizon. The tool is designed to be a single instance for every project (no multiple workspaces) - so simply use the new version for your next project and enjoy. However, if you want to upgrade and existing instance, you can  pull the latest containers on docker hub and rebuild the containers. 

**This action might be break the database, so be sure that you have a solid backup of your important data.**

```zsh
docker-compose pull
docker-compose up -d
```

With version 5 the backup and restore process were completely refactored to be more stable, so please make sure you are familiar with the new functions. https://github.com/evait-security/envizon/wiki/Usage#backup--restore