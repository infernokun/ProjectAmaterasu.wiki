Docker daemon needs to be enabled for the tcp port 2375.


```json
{
  "hosts": ["tcp://0.0.0.0:2375", "unix:///var/run/docker.sock"],
  "tls": true,
  "tlscacert": "/path/to/ca.pem",
  "tlscert": "/path/to/server-cert.pem",
  "tlskey": "/path/to/server-key.pem",
  "tlsverify": true,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```
in the `systemctl edit docker.service` add:
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd
```

then `systemctl restart docker`

`curl localhost:2375/containers/json`

```json
[{"Id":"ce9c2030ed1279fff8ad9d0d9c068ac30dc333cf0717bcd02c55e8cb9e88ee49","Names":["/09f48c43-de72-4c1c-9e5e-1eb8081d669d_nginx_1"],"Image":"nginx:latest","ImageID":"sha256:9bea9f2796e236cb18c2b3ad561ff29f655d1001f9ec7247a0bc5e08d25652a1","Command":"/docker-entrypoint.sh nginx -g 'daemon off;'","Created":1738545532,"Ports":[{"IP":"0.0.0.0","PrivatePort":80,"PublicPort":1114,"Type":"tcp"},{"IP":"::","PrivatePort":80,"PublicPort":1114,"Type":"tcp"}],"Labels":{"com.docker.compose.config-hash":"b5b58c5fe7a3b7e769d603c3e0567f34bc05b41c7e51b063515a0bc440e5e4dc","com.docker.compose.container-number":"1","com.docker.compose.oneoff":"False","com.docker.compose.project":"09f48c43-de72-4c1c-9e5e-1eb8081d669d","com.docker.compose.project.config_files":"dco-hunt_2025-02-01_13-11-41.yml","com.docker.compose.project.working_dir":"/app/amaterasu/39b5162b-4406-441a-995d-cfab270b3f72","com.docker.compose.service":"nginx","com.docker.compose.version":"1.29.2","maintainer":"NGINX Docker Maintainers <docker-maint@nginx.com>"},"State":"running","Status":"Up 2 seconds","HostConfig":{"NetworkMode":"09f48c43-de72-4c1c-9e5e-1eb8081d669d_default"},"NetworkSettings":{"Networks":{"09f48c43-de72-4c1c-9e5e-1eb8081d669d_default":{"IPAMConfig":null,"Links":null,"Aliases":null,"MacAddress":"02:42:ac:1a:00:02","NetworkID":"7a075935be20b1b93f8b3018bc8c7224f6472b88f7457215320e6b20a67853b8","EndpointID":"5bd7e277f236dcdc908a75214a324fb0f5b8957d993d46e114b66d4893262e4a","Gateway":"172.26.0.1","IPAddress":"172.26.0.2","IPPrefixLen":16,"IPv6Gateway":"","GlobalIPv6Address":"","GlobalIPv6PrefixLen":0,"DriverOpts":null,"DNSNames":null}}},"Mounts":[{"Type":"bind","Source":"/app/amaterasu/39b5162b-4406-441a-995d-cfab270b3f72/nginx/nginx.conf","Destination":"/etc/nginx/nginx.conf","Mode":"ro","RW":false,"Propagation":"rprivate"}]}]
```


Container Operations

    GET /containers/json (List containers)
    POST /containers/create (Create a container)
    POST /containers/(id)/start (Start a container)
    POST /containers/(id)/stop (Stop a container)
    GET /containers/(id)/json (Inspect a container)
    POST /containers/(id)/update (Update container resources)
    GET /containers/(id)/archive (Get an archive of filesystem content)
    PUT /containers/(id)/archive (Upload an archive to container)
    POST /containers/(id)/exec (Create an exec instance)

Image Operations

    GET /images/json (List images)
    POST /images/create (Pull an image)
    POST /build (Build an image)
    GET /images/(name)/json (Inspect an image)
    POST /images/(name)/push (Push an image)
    DELETE /images/(name) (Delete an image)

Network Operations

    GET /networks (List networks)
    POST /networks/create (Create a network)
    GET /networks/(id) (Inspect a network)
    DELETE /networks/(id) (Remove a network)
    POST /networks/(id)/connect (Connect a container to a network)
    POST /networks/(id)/disconnect (Disconnect a container from a network)

Volume Operations

    GET /volumes (List volumes)
    POST /volumes/create (Create a volume)
    GET /volumes/(name) (Inspect a volume)
    DELETE /volumes/(name) (Remove a volume)

System Operations

    GET /info (Display system-wide information)
    GET /version (Show the Docker version information)
    GET /_ping (Ping the Docker server)
    GET /events (Monitor Docker's events)
    POST /auth (Check auth configuration)

Swarm Operations

    POST /swarm/init (Initialize a new swarm)
    POST /swarm/join (Join an existing swarm)
    POST /swarm/leave (Leave a swarm)
    GET /swarm (Inspect swarm)

Service Operations

    POST /services/create (Create a service)
    GET /services (List services)
    GET /services/(id) (Inspect a service)
    DELETE /services/(id) (Delete a service)

Node Operations

    GET /nodes (List nodes)
    GET /nodes/(id) (Inspect a node)

Task Operations

    GET /tasks (List tasks)
    GET /tasks/(id) (Inspect a task)

Secret Operations

    POST /secrets/create (Create a secret)
    GET /secrets (List secrets)

Config Operations

    POST /configs/create (Create a config)
    GET /configs (List configs)

Plugin Operations

    GET /plugins (List plugins)
    POST /plugins/pull (Install a plugin)

Miscellaneous

    POST /containers/prune (Remove stopped containers)
    POST /images/prune (Remove unused images)
    POST /volumes/prune (Remove unused volumes)
    POST /networks/prune (Remove unused networks)

