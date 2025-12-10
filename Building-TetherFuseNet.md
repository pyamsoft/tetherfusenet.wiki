# Building TetherFuseNet

Generally speaking, you are on your own when attempting to build TetherFuseNet. I will try to help you with compilation issues, but I am not IT tech support and won't be able to troubleshoot every machine.

## My Build Setup

TetherFuseNet is coded and built on my own machine, which runs ArchLinux. I develop using the [Android Studio AUR package](https://aur.archlinux.org/packages/android-studio) running inside of a
[custom sandbox environment](https://github.com/pyamsoft/dots/blob/main/bin/jail).

## Compiling

Compilation should work as follows. Once you have cloned the project, you will be unable to sync Android Studio initially. This is because TetherFuseNet currently uses a custom fork of [Ktor](https://ktor.io/) due to [this open feature request](https://youtrack.jetbrains.com/issue/KTOR-7452/Provide-access-to-the-Socket-instance-before-connection-for-bindSocket-on-Android).

You will first need to build the [pyamsoft custom fork of ktor](http://github.com/pyamsoft/ktor). More detailed instructions for doing this can be found [here](https://github.com/pyamsoft/tetherfusenet/issues/348). Note that building KTOR can potentially take a long time (hours), and so you may instead wish to [edit the code and remove the couple of lines](https://github.com/pyamsoft/tetherfusenet/issues/351#issuecomment-2458472250) using the fork specific feature.

Once the ktor fork is built, you can then sync and assemble the TetherFuseNet project like you would normally for any other project.

### Ktor Fork

The Ktor fork is only needed currently because Ktor upstream does not support the TetherFuseNet feature for a preferred network for socket communication. If and when upstream does support this, the fork can be removed and TetherFuseNet should be able to be built as a normal project.

### Build Support
There is zero support for custom builds or tool chains. I am only one person and it is just not feasible to support every configuration under the sun, sorry.