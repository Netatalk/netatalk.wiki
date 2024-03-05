Since 2000, Netatalk has had an official [Webmin](https://webmin.com/) module for facilitating the administration of the AFP server via a user friendly Web GUI.

At the time of writing, a maintained module for the latest stable Netatalk v3 exists, as well as a legacy module for Netatalk v2. Find the source code and release tarballs for both in the [netatalk-webmin](https://github.com/Netatalk/netatalk-webmin) Git repository.

This page is meant to give an overview of the feature set and usage notes of the module. Installation instructions can be found in the respective README file, and will not be repeated here.

## v3 Module

The module index is the hub for all of the module's features. You can see the configured shared volumes, as well as start and stop the netatalk daemons from here.

<img src="https://netatalk.io/gfx/webmin3_1.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Create or edit a shared volume

<img src="https://netatalk.io/gfx/webmin3_2.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Create or edit volume presets

Can be used to streamline configuration of multiple volumes at once.

<img src="https://netatalk.io/gfx/webmin3_3.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Create or edit home shares

<img src="https://netatalk.io/gfx/webmin3_4.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Modify global server settings

Note: A subset of commonly used settings are exposed in the GUI.

<img src="https://netatalk.io/gfx/webmin3_5.png" alt="Webmin Module screenshot" width="75%" height="auto">

## v2 Module

The module index is the hub for all of the module's features. You can see the configured shared volumes and virtual servers, as well as start and stop the netatalk daemons from here.

<img src="https://netatalk.io/gfx/webmin2_1.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Create or edit shared volume

Complete support for all volume options are available when creating new or editing shared volumes.

<img src="https://netatalk.io/gfx/webmin2_2.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Global server settings

The most commonly used virtual AppleShare server options are available through the GUI.

<img src="https://netatalk.io/gfx/webmin2_3.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Config editor

An interactive config file editor is also available for manual fine tuning of settings.

<img src="https://netatalk.io/gfx/webmin2_6.png" alt="Webmin Module screenshot" width="75%" height="auto">

## Common Functions

### Connected user management

<img src="https://netatalk.io/gfx/webmin2_4.png" alt="Webmin Module screenshot" width="75%" height="auto">

### Server capabilities

The response from `asip-status` gives you an overview of the addresses and capabilities of the AFP server.

<img src="https://netatalk.io/gfx/webmin2_5.png" alt="Webmin Module screenshot" width="75%" height="auto">
