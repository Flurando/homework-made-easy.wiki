Q: How to make the container ip static?

A: Setup a custom bridge network for podman and use `--ip` to mannually assign an ip for the container.

Q: I don't want to use terminal/console!

A: Use [Podman Desktop](https://podman-desktop.io/downloads).

Q: Why not Docker?

A: They are interchangable for most usage, but podman is much easier to use if you need a proxy to connect with the registries.

Q: I don't have any remote server, nor want I set up home server!

A: If you can somehow sync the indexDB under your browsers, you can go smoothly without a server. However, I don't know how to achieve this, otherwise I would not put the stupid pushToRemoteServer and pullFromRemoteServer in project! Feel free to edit this if you have libre solutions for this. Or if you just want to finish a homework in a single browser/device, then export to PDF and submit, of course a server is not required. All these hassles are about syncing data!
