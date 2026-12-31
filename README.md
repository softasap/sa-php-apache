sa-php-apache
=============

Basic role for php-apache install, optional pre-configured xdebug support, optional global composer installation as composer{{php_version}}


Supported platforms
-------------------

The role installs the distribution's PHP (distro-tracked):

| Platform                 | PHP (observed) | Apache integration                 |
|--------------------------|----------------|------------------------------------|
| Ubuntu 24.04 (noble)     | 8.3            | mod_php (libapache2-mod-php)       |
| Debian 13 (trixie)       | 8.4            | mod_php (libapache2-mod-php)       |
| EL 9 (Rocky/Alma)        | 8.2            | php-fpm + proxy_fcgi (EL 9 dropped mod_php — no libphp package exists in the AppStream) |
| Alpine 3.19              | 8.2            | mod_php (php82-apache2)            |

The role now installs the apache webserver itself (a package no-op when a
companion `sa-apache` / `sa-lamp` already installed it).

Example of usage:

Simple

```YAML

     - {
         role: "sa-apache"
       }


     - {
         role: "sa-php-apache"
       }


```

Advanced

see box-example for full featured lamp install.

```YAML

     - {
         role: "sa-php-apache",
         option_install_xdebug: true,
         xdebug_remote_enable: 1
         # IMPORTANT - SETTING BELOW TO 1 ON PROD SERVERS RESULTS TO EXPLOIT
         # AS  xdebug_remote_host is ignored
         xdebug_remote_connect_back: 0
         xdebug_remote_host: "127.0.0.1"


         option_install_composer: true,

         php_family: default,

         pkg_dependencies:
           - git
           - curl
           - unzip

         php_extensions: []   # distribution package names, e.g. php-xml, php-mbstring

         timezone: "Europe/London",


       }


```

Migration notes (2026-12 boilerplate upgrade)
---------------------------------------------

What changed:

- **PHP is distro-tracked.** The legacy per-version family selector
  (`php_family`: 5.4/5.5/5.6/7.0/7.1/7.2, wired to `ppa:ondrej/php` for the
  EOL families) is removed: those PHP releases are EOL and modern distros
  each ship exactly one PHP (see table above). `php_family: default` keeps
  working and is now the only supported value.
- **Xdebug comes from the distribution** (3.x, e.g. `php-xdebug` /
  `php82-pecl-xdebug`). The legacy role compiled Xdebug 2.5.5 from source —
  that release predates PHP 8 and cannot be built against it. The legacy
  `xdebug.remote_*` options are mapped to xdebug 3 syntax
  (`xdebug.mode`, `xdebug.client_host`, `xdebug.discover_client_host`,
  `xdebug.start_with_request`); `php_xdebug_version` is no longer used.
  As in the legacy role, the debug-mode settings are scoped to the web
  SAPI (Debian: `apache2/conf.d`; Alpine/EL use the shared `conf.d`) so
  CLI tools (composer in particular) are not forced into debugger
  sessions. On Alpine the pecl package ships its module ini fully
  commented — the role uncomments the `zend_extension` line.
- **Composer** is installed from the official getcomposer.org installer
  onto the distribution PHP. The legacy per-version invoker script
  (`composer7.x`) is removed — modern distros ship exactly one PHP.
- **Extensions use distribution package names.** The legacy
  `php-mysql/intl/xmlrpc/curl/gd` defaults are installed as
  `php-mysql`, `php-intl`, `php-curl`, `php-gd` (Debian/Ubuntu),
  `php-mysqlnd`, `php-intl`, `php-gd` (EL), `php82-*` (Alpine). The
  `xmlrpc` extension was removed upstream in PHP 8 and is dropped.
- `libmysqlclient-dev` left the default dependency list (it was only
  needed for the removed source builds).
- **Platform matrix**: Ubuntu jammy/noble, Debian bookworm/trixie,
  EL 9, Alpine. Legacy xenial/bionic meta entries dropped.
- `apache_mode` (worker/prefork) is retained for backwards compatibility;
  modern Apache ships the event MPM and the distro handles the MPM choice,
  so the setting is effectively inert on current releases. For a mod_php +
  prefork combination see `sa-lamp`.
- `php_apache_user` / `php_apache_group` are retained as informational
  defaults (www-data); the distro SAPI packages ship their own runtime
  user configuration.

Testing
-------

Molecule scenarios (see `molecule/default/molecule.yml` and
`molecule/docker/`):

- `default` (libvirt/QEMU, local KVM): ubuntu2404, debian13, rocky9,
  alpine319.
- `docker` (CI): geerlingguy ubuntu2404 + ubuntu2604 containers.

Both verify a GOLD double round-trip: php executes a real fs write/read +
sha256 round-trip asserted against a control-side hash, and apache serves
a `.php` probe whose rendered output is asserted against control-side
values (proving mod_php/php-fpm integration, not just package presence).

```
poetry install
make molecule-libvirt
make molecule-docker
```

Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa-php-apache` role using the command


`
   ansible-galaxy install softasap.sa-php-apache
`

the role will be available in the folder `library/softasap.sa-php-apache`
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-php-apache"
       }

```




Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
