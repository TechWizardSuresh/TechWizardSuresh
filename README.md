# Hi, I’m Suresh Kumar 👋

I write Python checks for Linux systems monitored with Icinga and Nagios. I’m interested in what an alert tells the person on call. What changed? Which service needs attention? How can we reproduce the problem?

## Open-source contributions

Here are three changes I’ve proposed to [Linuxfabrik’s monitoring plugins](https://github.com/Linuxfabrik/monitoring-plugins).

| Check | What it helps you spot |
| --- | --- |
| [Docker and Podman images](https://github.com/Linuxfabrik/monitoring-plugins/pull/1827) | A registry tag now points to a different build, even though the local image is still recent. |
| [Nextcloud apps](https://github.com/Linuxfabrik/monitoring-plugins/pull/1828) | An upgrade disabled an app, or someone enabled a new one. An Icinga acknowledgement can accept the reviewed change. |
| [HTTP document freshness](https://github.com/Linuxfabrik/monitoring-plugins/pull/1825) | A report is still available over HTTP, but its last update was too long ago. |

## How I test

I use small local services to reproduce the conditions a check should detect. For the image checks, I ran `skopeo` against a local registry. For Nextcloud, I simulated an app disappearing, an operator acknowledging the change, and a second app change that needed a fresh alert.

[Browse my pull requests](https://github.com/pulls?q=is%3Apr+author%3ATechWizardSuresh)
