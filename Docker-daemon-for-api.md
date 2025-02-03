Docker daemon needs to be enabled for the tcp port 2375.


```json
{
  "hosts": ["tcp://0.0.0.0:2376", "unix:///var/run/docker.sock"],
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

