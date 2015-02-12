### Spin up some branch in an own docker image

Let's say you want a client review a specific branch without merging it back to master / develop. Open your fabfile.yaml and look for an existing environment similar to the one below. Copy and paste it and change the following values:


1. key ->   somebranch.clients.factorial.io: (from the example below)
2. branch ->   develop (from the example below)
3. port -> 2206 (always + 1 to avoid port collisions)
4. The complete docker part, name, host etc

```
  somebranch.clients.factorial.io:
    sshTunnel:
      bridgeUser: USER
      bridgeHost: clients.factorial.io
      bridgePort: 22
      destPort: 22
      # not used port
      localPort: 2206
      strictHostKeyChecking: false
    host: localhost
    # not used port
    port: 2206
    # don't worry the docker images don't support SSH
    user: root
    password: root
    # path to drupal's root folder
    rootFolder: /var/www/public
    gitRootFolder: /var/www
    # path to the site's folder
    siteFolder: /sites/default
    filesFolder: /sites/default/files
    backupFolder: /var/www/backups
    useForDevelopment: true
    # branch to pull
    branch: develop
    hasDrush: true
    supportsInstalls: true
    database:
      name: yourdbname
      user: root
      pass: somepassword
    docker:
      name: docker_image_name
      configuration: clients.factorial.io
      folder: folder_name
      vhost: clients.factorial.io
      repository: ssh://git@github.com/yourrepo.git
      tag: latest

```

Now check if the configuration get's listed:

    $ fab list

Install on remote machine:

    $ fab config:somebranch.clients.factorial.io docker:create

Wait at least 30 seconds after the command is run to let the docker image boot up.
Copy the ssh keys of all project members to the new instance

    $ fab config:somebranch.clients.factorial.io copySSHKeyToDocker

Install the database and a clean drupal install:

    $ fab config:somebranch.clients.factorial.io install

Copy live / staging data to the new instance

    $ fab config:somebranch.clients.factorial.io copyFrom:some-other-instance

