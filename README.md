# Stash Plugins
This repository contains plugins for [Stash](https://docs.stashapp.cc/).

## Installing

Plugins can be installed and managed from the **Settings** > **Plugins** page.

Plugins are installed using the **Available Plugins** section. First this repo must be added as a source. To do so click
**Add Source** and enter the following details:

**Name:**
```
lewd.toys (stable)
```
**Source URL:**
```
https://stashplugins.lewd.toys/stable/index.yml
```
**Local Path:**
```
lewd.toys/stable
```

Like this: 

<p align="center">
   <img src="./docs/add-source.png" alt="Screenshot of add source dialog">
</p>

Plugins can then be installed from the new **lewd.toys (stable)** section. 

<p align="center">
   <img src="./docs/install-plugin.png" alt="Screenshot of available plugins section">
</p>
<p align="center">

Once installed plugins can be 
updated or uninstalled from the **Installed Plugins** section.

### Development channel

The development channel has pre-release versions of plugins, for trying out changes before they reach the stable channel.
Expect the occasional bug. When a plugin has no pre-release newer than its stable version, both channels have the same
version.

To use it, add another source with the following details:

**Name:**
```
lewd.toys (develop)
```
**Source URL:**
```
https://stashplugins.lewd.toys/develop/index.yml
```
**Local Path:**
```
lewd.toys/develop
```

**Only install a plugin from one channel at a time.** Stash loads just one copy of a plugin, so to switch channels
uninstall the plugin from the **Installed Plugins** section first, then install it from the other channel's section.

### Installing manually

By default, Stash looks for plugin configurations in the plugins sub-directory of the directory where the stash config.yml is read. This will either be the `%USERPROFILE%\.stash\plugins` on Windows or `/root/.stash/plugins` on Unix systems (Mac, Linux, etc.) or the current working directory.

Plugins are added by adding configuration yaml files (format: `pluginName.yml`) to the plugins directory.

Loaded plugins can be viewed in the **Settings** > **Plugins** page. After plugins are added, removed or edited while
Stash is running, they can be reloaded by clicking **Reload plugins** button.
