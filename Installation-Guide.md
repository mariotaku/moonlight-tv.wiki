## webOS TV

### [Easy installation with dev-manager-desktop](https://github.com/webosbrew/dev-manager-desktop) (recommended)

### Important Notice

Following guides are referencing [LG's official documentation](http://webostv.developer.lge.com/develop/app-test).

Although Moonlight is a native application, Installing Moonlight on webOS TVs are the same as installing any other webOS applications. 
To install, you'll need to have developer mode enabled. Enabling developer mode won't cause data loss, or functionality limitation. However, developer mode is not persistent, which means you may need to enable it now and then.

> Developer Mode is disabled when:
> * The TV has been rebooted ten times while the TV is not connected to a network (webOS TV v1.x and v2.0).
> * Developer Mode has been enabled for 50 hours.
> * The Developer Mode login session is terminated.
>
> If you sign in to multiple TVs with one account, only the session of the latest TV that you sign in to is maintained. 
> After Developer Mode is disabled, the apps that are installed while you were using on Developer Mode are uninstalled, and you will be taken to the log-in screen of the Developer Mode app.

**Disclaimer: It's not known whether installing native applications violates any kinds of ToS, but proceed at your own risk. Never install or run any application you don't trust. Rooting your TV will void the warranty, and breaks DRM in some cases, causing apps like Netflix stop working.**

### Installing webOS TV SDK

Follow [SDK Installation Guide](https://webostv.developer.lge.com/sdk/installation/download-installer/). You'll only need Minimal Installer.

### Enabling Developer Mode and Connecting TV and Computer

Follow [Using Developer Mode App](https://webostv.developer.lge.com/develop/app-test/using-devmode-app/). Please note you may need to repeat this step to turn developer mode back ON when it turns off automatically.

### Installing Moonlight on TV

Follow [Deploying a Web App](https://webostv.developer.lge.com/sdk/command-line-interface/testing-web-app-cli/). Although the guide is for web app, it still works for Moonlight.