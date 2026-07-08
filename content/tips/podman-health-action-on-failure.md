+++
date = '2026-07-08T18:39:48+03:00'
draft = false
title = 'Podman Health Action on Failure'
authors = ["Artur Sannikov"]
+++

Rarely, some of my containers would fail and become unhealthy, for example,
Redis, on my Paperless quadlet-based pod. A simple restart works, but it
requires logging into the machine.

Podman has a solution to restart the container if it detects that it's
unhealthy. Or if using quadlets, it can be killed and then automatically
restarted by systemd. The option is
[HealthOnFailure](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#healthonfailure).
That's a pretty neat feature, that I'd like to introduce to most of my
containers.
