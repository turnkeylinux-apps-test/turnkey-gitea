Gitea - Git with a cup of tea!
==============================

`Gitea`_ is a painless self-hosted Git service. It is somewhat similar
to GitHub, Bitbucket and Gitlab. As well as support for Git revision
control, it also provides issue tracking and development wiki pages.
Gitea is a fork of Gogs, a lightweight code hosting solution written
in Go and published under the MIT license.

This appliance includes all the standard features in `TurnKey Core`_,
and on top of that:

- Gitea configurations:
   
   - Gitea 28.5.0 binary installed from upstream to /home/git/gitea.

     **Security note**: Updates to Gitea may require supervision so
     they **ARE NOT** configured to install automatically. See the
     `Gitea upgrade documentation`_ for instructions.

   - Set Gitea admin password and email on firstboot (convenience,
     security).
   - Set Gitea domain to serve on first boot (convenience).
   - Pre-configured to use MySQL (MariaDB) (recommended for production).
   - Includes Nginx pre-configured to reverse proxy to Gitea daemon, with
     SSL support out of the box (performance, security). WebSocket
     connections, used for notifications, are passed on as well.
   - reStructuredText (.rst) files are shown as formatted pages, like
     Markdown ones. They are rendered with "rst2html --no-file-insertion
     --no-raw".

- Includes postfix MTA (bound to localhost) for sending of email (e.g.
  password recovery). Also includes webmin postfix module for
  convenience.

Gitea Actions - CI/CD "Act" runners
-----------------------------------

`Gitea Actions`_ (similar functionality to GitHub Actions) are supported and
enabled on TurnKey Gitea appliance by default. Pre-built `Act runner`_ binaries
can be downloaded from Gitea. Builds on the Gitea host itself is supported but
discouraged, unless via Docker/Podman - which requires additional install and
configuration.

For further info, please read the `Gitea Actions`_ docs. Please see the
`act_runner Readme`_ for links to examples.

Credentials *(passwords set at first boot)*
-------------------------------------------

-  Webmin, SSH, MySQL: username **root**
-  Gitea: username **gitea** (or email entered at firstboot)

.. _Gitea: https://about.gitea.com/
.. _Gitea upgrade documentation: https://docs.gitea.com/installation/upgrade-from-gitea
.. _TurnKey Core: https://www.turnkeylinux.org/core
.. _Gitea Actions: https://docs.gitea.com/usage/actions/overview
.. _Act runner: https://dl.gitea.com/gitea-runner/
.. _act_runner Readme: https://gitea.com/gitea/act_runner/src/branch/main/examples#readme
