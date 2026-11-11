### PODMAN DOWN

If you get this error message when you make:
```
failed to connect to the docker API at unix:///run/user/44517609/podman/podman.sock; check if the path is correct and if the daemon is running: dial unix /run/user/44517609/podman/podman.sock: connect: no such file or directory
Error: executing /usr/libexec/docker/cli-plugins/docker-compose -f dev/compose.yml -p transcendance_dev up -d --build: exit status 1
make: *** [Makefile:25: dev] Error 1
```

Do this:

systemctl --user start podman.socket
