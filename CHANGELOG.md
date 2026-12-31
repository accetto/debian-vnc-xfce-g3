# CHANGELOG

## Project `accetto/debian-vnc-xfce-g3`

[User Guide][this-user-guide] - [Docker Hub][this-docker] - [Git Hub][this-github] - [sibling Wiki][sibling-wiki] - [sibling Discussions][sibling-discussions]

***

### Release 26.12.1

This is a maintenance release bringing the following improvements:

- `hooks/release_of` now saves an unexpected `curl` response into the file `scrap_release_of.log`, which will be cleared by the script `builder.sh` whenever the builder log is cleared. The file is always created and it can be empty if there have been no failures.

### Release 26.12

This is a maintenance release, which removes the resources for building the images based on `Debian 11 (bullseye)`.

- The `Debian 11 (bullseye)` images on the **Docker Hub** will not be updated any more and the current ones will be removed in the near future.

### Release 26.11

This is a maintenance release, bringing just a minor non-critical update.

Updated files:

- Hook script `release_of` can now report the available latest versions of the `brave-browser`, `chromium-browser` and `firefox-esr` installation packages.
  - Remark: The reported data is not actually required during the building process and the script is not really called, but it can be used manually for information. Available parameters:
    - `brave`
    - `chromium` (or `chromium-trixie`)
    - `chromium-bookworm`
    - `firefox` (or `firefox-trixie`)
    - `firefox-bookworm`

### Release 26.10.1

This is a maintenance release, bringing

- some improvements in the `stage_cache` layers in all Dockerfiles
- hook scripts `pre_build` and `build` ensure `BuildKit` by using `docker buildx build --load` instead of just `docker build`
  - Remark: `BuildKit` has been enforced also before by setting the environment variable `export DOCKER_BUILDKIT=1` in the hook script `secrets.rc`.

### Release 26.10 (G3v9)

This is the first `G3v9` release. It brings the following changes.

- It goes around the problem with the current `containerd` and the improved building pipeline, which has been introduced in the release `25.05 (G3v8)`. See also the [feedback-issue-603].

  - Since the *Docker Desktop* option `Use containerd for pulling and storing images` has been introduced some time ago, the command `docker build --cache-from=<local-helper-image-used-as-cache>` ignores the local helper image if the option is enabled.
  It always tries to pull the cache image from the registry instead of using the local image.
    - This release uses the local file system for caching the helper images.
    This option seems to perform better and it is easier to maintain than the other possible option with a local registry.
      - The path to the local helper cache is configurable via the environment variable `HELPER_IMAGE_CACHE_PATH`.
        - The variable is expected to be set in the file `hooks/secrets.rc`.
        - The default local cache path value is `./.buildx-cache`.
        - The local cache is automatically cleaned during the building.

- It improves usage of the `stage_cache` layers in all Dockerfiles, avoiding possible stale cache data.

- Both builder scripts `builder.sh` and `ci-builder.sh` can now take a new optional build parameter `--pull`, which is passed to the underlying [docker build][docker-build-command] command.

  - Command `docker build --pull` tells Docker to check the registry for a newer version of every base image referenced by `FROM`, even if a local copy already exists.
  - Benefits:
    - Incorporates updated base-image patches and security fixes.
    - Prevents builds from relying only on a possibly stale local base image.
    - Rebuilds dependent layers when the base image changes.
    - Does not disable the build cache or pull every dependency used by later commands.
  - Use it in CI or security-focused rebuilds. For fully reproducible builds, pin the base image by digest instead.
  - Note the difference in the command line syntax. For example:
    - `./builder.sh latest build --pull`
    - `./ci-builder.sh --pull all-no-push group latest`

- It deprecates the images based on `Debian 11 (bullseye)` because of [Debian-11-LTS-end-of-life].

  - You can still build the `Debian 11` images because I've pinned the `Debian Snapshot Version` in the `Dockerfile.xfce.11` (see the build argument `DEBIAN_SNAPSHOT=20260824T000000Z`).
    - However, keep in mind that
      - Support for building the `Debian 11` images will be removed from this project in the near future.
      - The `debian.org` says: "Starting in September 2026, Debian will not provide further security updates for Debian 11. A subset of "bullseye" packages will be supported by external parties."

### Release 26.08.2

This is a maintenance release.

Updated files:

- Script `docker/hooks/release_of` has been updated. Now it logs the unexpected `curl` responses into the file `docker/scrap_release_of.log`, which will be cleared by the script `builder.sh` whenever the builder log is cleared. The file is always created and it can be empty if there have been no failures.
  - Remark: The `release_of` in this project is actually an "empty" script for future use. Nevertheless, I prefer to keep the implementation synchronized with the sibling project [accetto/headless-coding-g3][accetto-headless-coding-g3].

### Release 26.08.1

This is a maintenance release.

Updated files:

- script `ci-builder.sh` - the new command `log get deploy` recognizes also pushing of builder images (when `FORCE_PUBLISHING_BUILDER_REPO=1`)
- script `copy_firefox_user_preferences.sh` - uses absolute paths to Firefox profiles because the relative ones did not work correctly in `Debian 11 (bullseye)`
- minor updates in README files for DockerHub

Updated versions:

- `noVNC` to version **1.7.0**
  - images based on `Debian 13` (`trixie`), `Debian 12` (`bookworm`), `Debian 11` (`bullseye`)
- `Debian 12` to version **12.15**

### Release 26.08

Improvements:

- `ci-builder.sh` has got a new command `log get deploy` for extracting the beginnings of all deployments (pushes) from the log file
  - Usage example: `./ci-builder.sh log get deploy`
- `hooks/release_of` now saves an unexpected `curl` response into the file `scrap-release_of-failed.tmp`, which will be deleted before beginning a new image build
- Mozilla has changed the `Firefox` profile root path from `${HOME}/.mozilla/firefox` to `${HOME}/.config/mozilla/firefox`. The updated script `copy_firefox_user_preferences.sh` handles both paths now.

### Release 26.05.2

This is a maintenance release.

Updated files:

- `vnc_startup.rc`
  - All required environment variables are validated individually one-by-one. There are listed in the array `required_vars`.

  - An empty VNC password is not working any more and therefore a non-empty one is enforced. Do not set the environment variable `VNC_PW` to an empty string!
    - Note that you can provide the password also
      - as part of the connection string if you're using a WebBrowser and `noVNC`
        - example: `http://localhost:36901/vnc_lite.html?password=headless`
      - via the command line parameter `-PasswordFile` if you're using the `TigerVNCViewer`
        - example: `vncviewer64.exe" -PasswordFile my.pass :35901`
        - you'll need to generate the `my.pass` file using the `vncpasswd` utility

### Release 26.05.1

This is a maintenance release.

Fixed the [Issue #2](https://github.com/accetto/debian-vnc-xfce-g3/issues/2) `Publishing the 'latest' images overwrites also the '12' ones`.

### Release 26.05

This is a maintenance release. Most of the updates are related to the `TigerVNC v1.16.2`, which has been introduced in the previous release.

Updated files:

- `vnc_startup.rc`
  - The `TigerVNC 1.16.2` has deprecated the folder `$HOME/.vnc` and the new path for the configuration files (`config`, `passwd`) is now `$HOME/.config/tigervnc`
    - This does not apply to the images based on the `Debian 11` that do not work with the `TigerVNC 1.16.2` and therefore still include the `TigerVNC 1.13.1`.
  - a new variable `VNC_CONFIG_HOME` is used for configuring the correct path for the VNC configuration files

- `Dockerfile.xfce.13`, `Dockerfile.xfce.12` and `Dockerfile.xfce.11`
  - The standard Linux help viewer `man` has been added (at `stage_tools`).

### Release 26.04

This is a maintenance release.

Updated versions:

- `TigerVNC` to version **1.16.2**
  - only in images based on `Debian 13` (`trixie`) and `Debian 12` (`bookworm`)
  - avoid using an empty VNC password (environment variable `VNC_PW`) with this version

### Release 25.08.2 (Milestone)

This release brings new images based on the current **Debian 13**.
The images based on the previous **Debian 12** and **Debian 11** will still be published into the same repositories.

Please note that the container screenshots in the README files for the Docker Hub are not updated yet.

### Release 25.08.1

This release brings new images with the open-source [Brave Browser][brave], which is based on the open-source [Chromium Browser][chromium] and includes a built-in private AI assistant.

The [Brave Browser][brave] is installed from the Brave's official **Release Channel** repositories.
However, in Docker containers it needs to be launched with the `--no-sandbox` option.
It's similar to the [Chromium Browser][chromium].
You should be aware of the implications. The images are intended for testing and development.

### Release 25.08

The way the `Firefox Browser` is installed has been changed, following the [official Mozilla recommendations](https://support.mozilla.org/en-US/kb/install-firefox-linux?as=u&utm_source=inproduct).

The warning `Some of Firefox's security features may offer less protection on your current operation system` should not come any more.

Updated versions:

- `Firefox` to version **140.1.0esr**

### Release 25.05.1

This is a maintenance release.

Updated versions:

- `TigerVNC` to version **1.15.0**
  - only in images based on `Debian 12` (`bookworm`)
  - avoid using an empty VNC password (environment variable `VNC_PW`) with this version

### Release 25.05 (G3v8)

This is the first `G3v8` release.
It fixes the badge service problem and brings some improvements in the building pipeline and utilities.
There are also updates and fixes of several [sibling Wiki][sibling-wiki] pages.

The service **Badgen.net**, which was unreachable for some time already, has been replaced by the service [Shields.io][service-shields-io].

Consequently, all README files of all `accetto` [Generation 3][dashboard-dockerhub] repositories on the **Docker Hub**  had to be updated.

This is what you need to do in such case:

- Update all project files named `readme-append.template`
  - Replace the string `https://badgen.net/https/gist.` by the string `https://img.shields.io/endpoint?url=https://gist.`
  
- Use the utility script `util-readme.sh` from the project folder `/util` to generate the files `scrap-readme.md` for each repository.
The file `readme-util-readme-examples.md` describes the utility.

- Copy the content of the `scrap-readme.md` to the description page of the related repository on the **Docker Hub**.

  Note that you have to process the repositories one-by-one, because the same output file `scrap-readme.md` is overwritten each time the utility script is executed.

#### Changes in the building pipeline and utilities

- The updated hook script `post_push`, which updates the `deployment gists` on the **GitHub**, now extracts the badge values ad-hoc from the locally available images. Those can be just built locally or also pulled from the **Docker Hub**. There is no need to re-build them and to go through the `pre_build` phase just for updating the deployment gists. This change allows refreshing the gists using the "historical" data extracted from the previously published images.

- The actual gist update is implemented in the supporting hook script `util.rc`. The addition of up to 3 automatic retries has made the updating more reliable.

*Just a reminder:* Deployment gists are publicly accessible files on the **GitHub**, that contain values used for generating the badges for the README files, that are published on the **Docker Hub**.

The new functionality is available through the updated utility scripts `ci-builder.sh`, which has got the following new commands:

- `list`
- `pull`
- `update-gists`
- `helper-help`

The added hook script `helper` supports the new commands.

The updated utility `ci-builder.sh`can now accept also the Debian version numbers as the blend values. For example, `12` instead of `latest` or `bookworm`, `11` instead of `bullseye`.

Please check the file `readme-ci-builder.md` for more description.

The updated hook script `cache` checks if the shared `g3-cache` directory, which is defined by the environment variable `SHARED_G3_CACHE_PATH`, is reachable and writable.
The shared `g3-cache` update will be skipped otherwise.

#### Fixes

The hook script `pre_build` removes the helper images if there will be no `build` script call.
It's then, when the helper temporary file `scrap-demand-stop-building` is present.

### Release 25.04

Availability checking of the `wget` utility has been added.
The utility is used by the `cache` hook script for downloading of selected packages into the `g3-cache` folders.
It's generally not available on Windows environments by default.
You can install it or to build on an environment, where the utility is available (e.g. WSL or Linux).

The checking can be skipped by setting the environment variable `IGNORE_MISSING_WGET=1`.

The selected packages still will be downloaded into a temporary image layer, but not into the project's
`.g3-cache` folder nor the shared one, defined by the variable `SHARED_G3_CACHE_PATH`.

Other changes:

- The `ci-builder.sh` script's command `log get errors` now lists building errors and also warnings.

Updated components:

- `noVNC` to version **1.6.0**
- `websockify` to version **0.13.0**

### Release 25.03 (G3v7)

This is the first `G3v7` release, bringing an improved building pipeline.

The helper script `ci-builder.sh` can build final images significantly faster, because the temporary helper images are used as external caches.

Internally, the helper image is built by the `pre_build` hook script and then used by the `build` hook script.

The helper image is now deleted by the `build` hook script and not the `pre_build` hook script as before.

The `Dockerfiles` got a new metadata label `any.accetto.built-by="docker"`.

#### Remarks

If you would build a final image without building also the helper image (e.g. by executing `builder.sh latest build`), then there could be an error message about trying to remove the non-existing helper image.
You can safely ignore the message.

For example:

```shell
### The next line would build the helper image, but it was not executed.
#./build.sh latest pre_build

./build.sh latest build

### then somewhere near the end of the log
Removing helper image
Error response from daemon: No such image: accetto/headless-debian-g3_latest-helper:latest
```

### Release 25.01

This is a maintenance release.

Updated components:

- `noVNC` to version **1.5.0**
- `websockify` to version **0.12.0**

#### Remarks about `xfce4-about`

The version of the currently running `Xfce4` can be checked by the utility `xfce4-about`.
It can be executed from the terminal window or by the start menu item `Applications/About Xfce`.

However, the utility requires the module `libGL.so.1`, which is excluded from some images, to keep them smaller.

The module can be added in running containers as follows:

```shell
sudo apt-get update
sudo install libgl1
```

### Release 24.09.1

This is a fix release, finishing the changes announced in the previous release.

Changes:

- Default user `headless:headless (1000:1000)` has been changed to `headless:headless (1001:1001)`.
  - This change has been only done to keep the containers uniform with the ones from the sibling `Ubuntu` projects.

### Release 24.09 (G3v6)

This is the first `G3v6` release.
However, it's a maintenance release and the version number has been increased just to keep it synchronized with the **sibling project** [accetto/ubuntu-vnc-xfce-g3][accetto-github-ubuntu-vnc-xfce-g3].
The previous version `G3v5` will still be available in this repository as the branch `archived-generation-g3v5`.

Changes:

- **[Sorry, this one change actually comes in the next release.]** - Default user `headless:headless (1000:1000)` has been changed to `headless:headless (1001:1001)`.
  - This change has been only done to keep the containers uniform with the ones from the sibling `Ubuntu` projects.
- The directive `syntax=docker/dockerfile:experimental` has been removed from all Dockerfiles.
- The `noVNC` starting page has been updated in all images.
  - If no `noVNC Client` is selected, then the `Full Client` will start automatically in 10 seconds.
- The hook script `release_of` has been updated with the intention to report more helpful building errors.

### Release 24.03 (G3v5)

This is the first `G3v5` release.

*Remark*: The version numbers `G3v2`, `G3v3` and `G3v4` have been skipped, to align the numbering with the **sibling project** [accetto/ubuntu-vnc-xfce-g3][accetto-github-ubuntu-vnc-xfce-g3].

The updated script `set_user_permissions.sh`, which is part of Dockerfiles, skips the hidden files and directories now.
It generally should not have any unwanted side effects, but it may make a difference in some scenarios, hence the version increase.

### Release 23.12

This is a maintenance release.

- Updated Dockerfiles
  - file `.bashrc` is created earlier (stage `merge_stage_vnc`)
- Updated file `example-secrets.rc`
  - removed the initialization of the variables `FORCE_BUILDING` and `FORCE_PUBLISHING_BUILDER_REPO` (unset means `0`)
  - the variables are still used as before, but now they can be set individually for each building/publishing run

### Release 23.11

- Added file `$HOME/.bashrc` to all images.
It contains examples of custom aliases
  - `ll` - just `ls -l`
  - `cls` - clears the terminal window
  - `ps1` - sets the command prompt text

- Added more 'die-fast' error handling into the building and publishing scripts.
They exit immediately if the image building or pushing commands fail.

### Release 23.08.1 (Milestone)

This release brings new images based on the current **Debian 12**.
The images based on the previous **Debian 11** will still be published into the same repositories.

Other changes:

- hook scripts `env.rc`, `push` and `post_push` have been updated
- handling of multiple deployment tags per image has been improved and it covers also publishing into the builder repository now
  - also less image pollution by publishing
- file `readme-local-building-example.md` got a new section `Tips and examples`, containing
  - `How to deploy all images into one repository`

Main updated components:

- `Debian` to version **12.1**
- `Xfce` desktop to version **4.18**
- `Mousepad` to version **0.5.10**
- `nano` to version **7.2**
- `Python` to version **3.11.2**

### Release 23.08

This release brings updated and significantly shortened README files, because most of the content has been moved into the new [User guide][this-user-guide].

### Release 23.07.1

This release brings some enhancements in the Dockerfile and the script `user_generator.rc` with the aim to better support extending the images.

### Release 23.07

This release introduces a new feature `FEATURES_OVERRIDING_ENVV`, which controls the overriding or adding of environment variables at the container startup-time.
Meaning, after the container has already been created.

The feature is enabled by default.
It can be disabled by setting the variable `FEATURES_OVERRIDING_ENVV` to zero when the container is created or the image is built.
Be aware that any other value than zero, even if unset or empty, enables the feature.

If `FEATURES_OVERRIDING_ENVV=1`, then the container startup script will look for the file `$HOME/.override/.override_envv.rc` and source all the lines that begin with the string 'export ' at the first position and contain the '=' character.

The overriding file can be provided from outside the container using *bind mounts* or *volumes*.

The lines that have been actually sourced can be reported into the container's log if the startup parameter `--verbose` or `--debug` is provided.

This feature is an enhanced implementation of the previously available functionality known as **Overriding VNC/noVNC parameters at the container startup-time**.

Therefore this is a **breaking change** for the users that already use the VNC/noVNC overriding.
They need to move the content from the previous file `$HOME"/.vnc_override.rc` into the new file `$HOME/.override/.override_envv.rc`.

### Release 23.03.2

This release mitigates the problems with the edge use case, when users bind the whole `$HOME` directory to an external folder on the host computer.

Please note that I recommend to avoid doing that. If you really want to, then your best bet is using the Docker volumes. That is the only option I've found, which works across the environments. In the sibling discussion thread [#39](https://github.com/accetto/ubuntu-vnc-xfce-g3/discussions/39) I've described the way, how to initialize a bound `$HOME` folder, if you really want to give it a try.

Main changes:

- file `.initial_sudo_password` has been moved from the `$HOME` to the `$STARTUPDIR` folder
- file `.initial_sudo_password` is not deleted, but cleared after the container user is created
- startup scripts have been adjusted and improved
- readme files have been updated

### Release 23.03.1

This is a maintenance release aiming to improve the scripts and documentation.

### Release 23.03

- updated with `TigerVNC 1.13.1` bugfix release
- also some updates in readme files

### Release 23.02

The initial version of the project has been derived from the sibling project [accetto/ubuntu-vnc-xfce-g3][accetto-github-ubuntu-vnc-xfce-g3] (version G3v4, release 23.02.1).

***

[this-user-guide]: https://accetto.github.io/user-guide-g3/

[this-docker]: https://hub.docker.com/u/accetto/

[this-github]: https://github.com/accetto/debian-vnc-xfce-g3/

[accetto-github-ubuntu-vnc-xfce-g3]: https://github.com/accetto/ubuntu-vnc-xfce-g3

[accetto-headless-coding-g3]: https://github.com/accetto/headless-coding-g3

[sibling-wiki]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki

[sibling-discussions]: https://github.com/accetto/ubuntu-vnc-xfce-g3/discussions

[service-shields-io]: https://shields.io/

[dashboard-dockerhub]: https://github.com/accetto/dashboard/blob/master/dockerhub-dashboard.md

[brave]: https://brave.com/
[chromium]: https://www.chromium.org/Home

[feedback-issue-603]: https://github.com/docker/desktop-feedback/issues/603

[Debian-11-LTS-end-of-life]: https://www.debian.org/News/2026/20260831

[docker-build-command]: https://docs.docker.com/reference/cli/docker/buildx/build/
