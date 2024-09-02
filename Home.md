Frequently asked questions
==========================

Table Of Contents
-----------------

*   [How complete are the backends?](#how-complete)
*   [Why can't I add or remove software sources](#repo-add-remove)
*   [Can I include formatting characters in package descriptions?](#markup)
*   [Does PackageKit support 1-Click Install?](#1-click-install)
*   [How does the command not found functionality work?](#command-not-found)
*   [Why is there a session service and and a system service?](#session-system)
*   [How do I use PackageKit in my application?](#session-methods)
*   [Why don't I get update details with Fedora Rawhide?](#rawhide-updates)
*   [What do the tray icons mean?](#tray-icons)
*   [What if we don't support percentage updates?](#no-percentage-updates)
*   [Why are the remaining times sometimes wildly wrong?](#remaining-times)
*   [How will PackageKit support all the different options?](#different-options)
*   [Error codes are different on each backend?](#error-codes)
*   [Installing packages needs user interaction!](#user-interaction)
*   [Does PackageKit replace up2date?](#up2date)
*   [Is PackageKit a system daemon, always running and using resources?](#system-daemon)
*   [How does PackageKit handle dependencies?](#dependencies)
*   [How does PackageKit work with multiple users?](#multiple-users)
*   [Can users still use their normal package managers?](#use-existing-tools)
*   [Is there an organization sponsoring development of PackageKit?](#corporate-sponsor)

* * *

### How complete are the backends?

Backends do not have to be complete when they are added to PackageKit. If a feature is not present then it is hidden in the UI, which will explain why on some distributions the client tools look a little different to other distributions. You can see the latest feature matrix [here](pk-matrix.html).

* * *

### Why can't I add or remove software sources?

In the software source viewer you can enable and disable repositories, but you cannot rename, add or remove them. This is a deliberate design choice chosen for the following reasons:

*   The mirrorlist and source URL formats are very different between distributions
*   There are better ways of adding sources, for instance installing the `_repo_-release.rpm` package which also adds the GPG keys
*   Removing the `repo-release.rpm` removes the repo and any temporary files
*   Renaming a repo has no purpose

### Can I include formatting characters in package descriptions?

Yes, as long as the descripions are formatted with [Markdown](http://en.wikipedia.org/wiki/Markdown) then the descriptions will be formatted correctly in client programs. Using Markdown is a deliberate choice as it does not force the vendor to adopt any specific markup language. An example Markdown package description would be:

GNOME Power Manager uses the information and facilities
provided by HAL displaying icons and handling user
callbacks in an \*\*interactive\*\* GNOME session.

The following \*GUI\* programs are provided:
\* \`gnome-power-preferences\` - set policy and change preferences
\* \`gnome-power-statistics\` - view power graphs and device history

This would be rendered by a text program as:

GNOME Power Manager uses the information and facilities provided by HAL
displaying icons and handling user callbacks in an interactive GNOME session.

The following GUI programs are provided:
\* gnome-power-preferences - set policy and change preferences
\* gnome-power-statistics - view power graphs and device history

A GUI front-end would format the text like this:

GNOME Power Manager uses the information and facilities provided by HAL displaying icons and handling user callbacks in an **interactive** GNOME session.

The following _GUI_ programs are provided:

*   `gnome-power-preferences` - set policy and change preferences
*   `gnome-power-statistics` - view power graphs and device history

Update descriptions are also processed for markdown, for example:

![](img/gpk-markdown.png)

* * *

### How does the command not found functionality work?

The command not found functionality is a bash extension that allows PackageKit to suggest similar commands, or to offer to install packages to provide commands. It's probably best to click on the image and watch the video.

[![](img/pk-command-not-found.png)](videos/pk-command-not-found.ogv)

* * *

### Does PackageKit support 1-Click Install?

No, as they are a potential security problem. The issues are as follows:

*   That some developer creates a repository with a package with a higher package epoch, and then the distro releases a critical security package (with an updated version, but smaller epoch) and the package does not get upgraded, leaving the user vulnerable.
*   The user installs some random repository, where the developer pushes a few svn packages. The developer gets bored, and stop produces updates, and then one of the old packages blocks on the distribution update, causing no further automatic system updates.
*   There's no signing of 1-click-install files, so we can't actually be sure that they come from a reputable source.
*   There's no localization in the 1-click-files. For instance, if we only show a French language speaker a description of "remote exploit trojan" they are not going to understand the description.

So what's the solution? Using a standard `$vendor-release.rpm` or `.deb` you can ship the standard repo or source with a signed GPG key. PackageKit also supports [catalogs](#catalogs) which can install sets of files provided by your distro.

Quoting Sebastian Heinlein, _Allowing to easily add third party repositories and install third party software without a certification infrastructure is like opening the gates to hell. Most user just don't have got the technical understanding to handle this well._

* * *

### Why is there a session service **and** and a system service?

PackageKit runs a process `packagekitd` that is a daemon that runs per-system. The daemon lets you schedule transactions using either the raw [DBUS methods](http://gitweb.freedesktop.org/?p=packagekit.git;a=blob;f=src/org.freedesktop.PackageKit.Transaction.xml), or using [libpackagekit](http://www.packagekit.org/gtk-doc/PkClient.html). The transactions are very fine grained, so an application would have to manage [the transaction process](http://www.packagekit.org/gtk-doc/introduction-ideas-transactions.html) itself. This would mean handling the EULA and GPG callbacks in each application. This is less than ideal.

For this reason, a session helper is provided which makes all the complexity go away; it handles all the GPG key authentication and EULA agreements, and also works with authentication agent and user settings. Using the session service is also designed to be synchronous, which means you can send the DBUS call and just wait for the result, rather than managing callbacks to update custom GUIs.

The session helper is implemented in `gpk-update-icon` on GNOME, and is also availble when `apper` is installed on KDE. If you want full integration using [custom dialogs](http://www.packagekit.org/img/gpk-added-deps.png) without running the extra session process, then use libpackagekit. If you don't care, and just want things to _work_ then [use the session interface](http://www.packagekit.org/pk-faq.html#session-methods). If you want a demo, you can download [session.c](files/session.c) for a session example and [system.c](files/system.c) as a system example.

Compile with:

gcc -o session -Wall session.c \`pkg-config --cflags --libs gio-2.0\`
gcc -o system -Wall system.c \`pkg-config --cflags --libs packagekit-glib\`

* * *

### How do I use PackageKit in my application?

Using the shared session interface you can use the following DBUS methods to make PackageKit just do the right thing. All the additional [confirmation, package downloads, GPG and EULA prompting is done automatically.](http://www.packagekit.org/gtk-doc/introduction-ideas-transactions.html)

The DBUS methods are designed to be run syncronously, but can be run async using `g_dbus_proxy_call` and getting the status with `g_dbus_proxy_call_finish`. There is example code available [in c](files/session.c) or [in python](files/session.py).

The methods available on this interface are:

*   `InstallPackageName("openoffice-clipart")`
*   `InstallProvideFile("/usr/share/fonts/sarai/Sarai_07.ttf")`
*   `InstallLocalFile("/home/dave/Desktop/lirc-0.6.6-4.rhfc1.dag.i686.rpm")`
*   `InstallMimeType("application/x-rpm")`
*   `InstallFont("lang(en_GB)")`

Please email me or the [mailing list](http://lists.freedesktop.org/mailman/listinfo/packagekit) if you have any other questions

* * *

### Why don't I get update details with Fedora Rawhide?

The Rawhide repository does not supply metadata needed for the update-viewer to display extra information about the update, such as changelogs, CVE and bugzilla references. Only released versions of Fedora have this metadata.

* * *

### What if the backend package manager doesn't support percentage updates?

You don't have to have a backend that supports percentage updates. If you don't know the progress, just emit NoPercentageUpdates and then the UI should just do the right thing and spin backwards and forwards.

* * *

### Why are the remaining times sometimes not present or wildly wrong?

The remaining time to completion of the transaction is calculated using an average time of the time between percentage updates points, extrapolated to 100%. This means that backends that give accurate and frequent percentage-changed signals will get accurate times.

If a backend updates the percentage using very course updates (e.g. 20%, 40%, 60%, 80%, 100%) then the remaining time algorithm will not perform well. Similarly, if the duration of 0% to 50% takes 2 minutes and 50% to 100% takes 10 minutes then at first the time will be reported under the true time to completion. It is up to the backends to map the transaction progress to fine-granularity accurate percentage updates, at least as best as possible.

* * *

### With all the differences between backends, how will PackageKit support all the different options?

Backends don't have to support all options of all methods. Just set an error and return false if not implemented.

* * *

### But error codes are different on each backend?

Error codes have to be standardized so they can be localized. The error detail field can just be the untranslatable output. If you are creating a backend and you need another error enum, mention it and we can add it to the supported list.

* * *

### How will PackageKit handle installation an application that needs user interaction?

Upgrading, installing or removing packages **has to be 100% silent**.

The user cannot be prompted mid-transaction for questions as these will not be handled in PackageKit. The backend should do the right thing, as these questions mean very little to the average user.

The reasons for this are as follows:

*   The messages cannot be translated as the daemon is running in the C locale, and there may be multiple running session clients in different locales.
*   Stopping the transaction and waiting for input would also mean the methods are no longer "fire and forget".
*   Security updates can now be performed automatically, i.e. when the user is idle. There's no user at the console in this case to answer questions.
*   Due to the client/server split of PackageKit, a non-root user would be able to change the answer of debconf scripts, and another PolicyKit role would have to be defined. In this case a situation could arise where a user is able to update software, but not agree to EULAs, thus making the transaction invalid and impossible.

EULAs or other agreements will have to be agreed to **before** the transaction is processed using the `EulaRequired` signal. EULAs should preferably be shown per-user - i.e. the first time an application is run.

PackageKit will not install packages with broken maintainer scripts that require a stdin. [Debian](http://www.debian.org/doc/debian-policy/ch-binary.html#s-maintscriptprompt) policy clearly says that prompting on `stdin` instead of using debconf is deprecated. If this is attempted the backend should detect this and error out of the transaction with `PK_ERROR_ENUM_BROKEN_PACKAGE`. **We cannot and will not ask the user for random standard input.**

See the [Debian PackageKit wiki](http://wiki.debian.org/PackageKit) for more details and further discussion.

If the transaction needs to tell the user something, the `Message()` method can be used that will localise the message up the stack, and also give the user a way of ignoring duplicate messages of this type. We really don't want to be doing things like [this](http://tieguy.org/blog/2008/04/11/second-worst-dialog-i-saw-during-a-recent-ubuntu-upgrade/) or [this](http://weblogs.mozillazine.org/gerv/archives/2008/04/upgrading_to_hardy.html).

* * *

### Does PackageKit replace up2date?

PackageKit does not replace up2date. PackageKit is a way for users to interact with the packaging system, not for an administrator to install software on remote machines.

* * *

### Is PackageKit a system daemon, always running and using resources?

PackageKit is not yet another system daemon. It quits when not doing anything, and only starts when something wants information or a task completed.

* * *

### How does PackageKit handle dependencies?

PackageKit **does not do** dependency resolution. This problem has already been solved by the backend systems and we don't really want to re-invent the wheel.

PackageKit does not have the fine-grained API to do everything. For instance, synaptic should still use libapt as can do much more than can be provided by PackageKit.

* * *

### How does PackageKit work with multiple users?

PackageKit is designed from the ground up to work with fast user switching and logging in and out of sessions during upgrades. You can start a package install, log out, log in as another user, all without corruption.

* * *

### Can users still use their normal package managers and backends, such as Yum, APT or Conary?

PackageKit does not stop you using the low level tools, in fact it quits as soon as possible if a native tool is waiting to be run.

* * *

### Is there an organization or corporation sponsoring development of PackageKit?

PackageKit is not sponsored by anyone, although I now work at Red Hat full time on PackageKit and several other projects.
  
  
  
  
  
  
  
  
  
