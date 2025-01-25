# Netatalk Webmin Module

The initial version of the Netatalk [Webmin](https://webmin.com/) module was developed around 2000. It facilitates the administration of the AFP server via a user friendly Web GUI.

As of Netatalk 4.0, the Webmin module is bundled with Netatalk proper. For the old stable versions Netatalk v3 and Netatalk v2 exist, find the source code and release tarballs in the [netatalk-webmin](https://github.com/Netatalk/netatalk-webmin) Git repository.

The module is tested on Debian, Fedora, and Solaris.

This page is meant to give an overview of the feature set and usage notes of the module. Installation instructions can be found in the module's [README](https://github.com/Netatalk/netatalk/blob/main/contrib/webmin_module/README.md) file, and will not be repeated here.

## Capabilities

Netatalk v4 combines the best aspects of Netatalk v3 and v2, so the Netatalk Webmin module does the same. While building on the solid foundations of the v3 module, it adds the ability to manage AppleTalk services.

<img src="https://netatalk.io/gfx/webmin4-1.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 4.0 module)_

### Create or edit a shared volume

<img src="https://netatalk.io/gfx/webmin3_2.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 3.x module)_

### Create or edit volume presets

Can be used to streamline configuration of multiple volumes at once.

<img src="https://netatalk.io/gfx/webmin3_3.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 3.x module)_

### Create or edit home shares

<img src="https://netatalk.io/gfx/webmin3_4.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 3.x module)_

### Modify global server settings

<img src="https://netatalk.io/gfx/webmin3_5.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 3.x module)_

### Connected user management

Each connected user has its own forked `afpd` daemon process that is owned by that user. By killing the process, the connected user will be effectively kicked off the server.

<img src="https://netatalk.io/gfx/webmin2_4.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 2.x module)_

### Server capabilities

The response from `asip-status` gives you an overview of the addresses and capabilities of the AFP server.

<img src="https://netatalk.io/gfx/webmin2_5.png" alt="Webmin Module screenshot" width="75%" height="auto">

_(Screenshot from 2.x module)_