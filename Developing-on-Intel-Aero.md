_Prior to developing on Intel-Aero, familarize yourself with yocto [project quick start](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html)_

***

## Develop on Intel Aero
### Getting the BSP source code

Repo is a tool that makes it easier to work with several Git repositories, originally created by and for Android development. It has since been used for other projects. For more information about Repo, see the [Android documentation](https://source.android.com/source/downloading).

To install Repo:

1. Make sure you have a bin/ directory in your home directory and that it is included in your path:
    ```bash
    $ mkdir ~/bin
    $ PATH=~/bin:$PATH
    ```
1. Download the Repo tool and ensure that it is executable:
    ```bash
    $ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    $ chmod a+x ~/bin/repo
    ```
Initialize repo and all repositories:

1. Configure git with your real name and email address:
    ```bash
    $ git config --global user.name "Your Name"
    $ git config --global user.email "you@example.com"
    ```

1. Initialize repository with our manifest
    ```bash
    repo init -u https://github.com/intel-aero/intel-aero-manifest.git
    ```

    This will initialize the repositories to the development master branch. You may want to get a previous version instead. For example, to get version v1.3:

    ```bash
    repo init -u https://github.com/intel-aero/intel-aero-manifest.git -m v1.3.xml -b refs/tags/v1.3
    ```

1. Download all repositories
    ```bash
    repo sync
    ```

### Build

In order to build the BSP you will need to initialize your environment:

```bash
cd poky
TEMPLATECONF=meta-intel-aero/conf . oe-init-build-env
```

You will be changed to the build directory. Now type the following command to build the final image:

```bash
bitbake intel-aero-image
```

### Flashing

With the image built, it's time to [flash it.](https://github.com/intel-aero/meta-intel-aero/wiki/02-Initial-Setup#flashing)