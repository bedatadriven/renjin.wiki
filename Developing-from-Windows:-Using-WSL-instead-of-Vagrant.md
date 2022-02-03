An alternative to Vagrant is WSL (Windows subsystem for Linux). I have found it much faster and easier to work with than Vagrant on Windows.

To set it up do as follows:

1. Download the Ubuntu 16.04 WSL image from https://aka.ms/wsl-ubuntu-1604 (it is no longer available from Microsoft Store)
2. Double click the file to install it
3. Run `apt update && apt install make gcc-4.7 gcc-4.7-plugin-dev gfortran-4.7 g++-4.7 gcc-4.7.multilib g++-4.7-multilib unzip zip libz-dev`
4. Install SDK Man: `curl -s "https://get.sdkman.io" | bash` (to easily switch between java versions, but if you prefer you can do `install openjdk-8-jdk maven` instead)
5. `source ~/.sdkman/bin/sdkman-init.sh` so you dont have to close and open the wsl terminal
6. `sdk install java 8.0.322-librca` (you can do `sdk list java` first for alternatives)
7. `sdk install maven 3.6.3` (you can do `sdk list maven` first for alternatives)
8. `sdk install gradle 6.6.1` (you can do `sdk list gradle` first for alternatives)
9. Fork the bedatadriven/renjin git repo
9. clone the fork e.g. `git clone git@github.com:myGithubAccount/renjin.git `
10. create a symlink to you .m2 repository dir (so you can do ./gradlew publishToMavenLocal and also save some disk space): `mkdir ~/.m2 && ln -s /mnt/c/Users/[your username]/.m2/repository ~/.m2/repository`

Now you can build the renjin project with `cd renjin && ./gradlew build`.

Note: in this setup, the renjin code is not cloned to a Windows folder. This means that either you use a text editor, install some x client or make another clone to your windows dir and sync (`rsync -r /mnt/c/projects/renjin ~/renjin`) any changes you make in you windows IDE of choice (e.g intellij). Performance is better in this case if you run WSL 2. I have not managed to build renjin successfully (test failures) when building in a windows directory directly. However, if you are running Windows Insiders preview build 20211 or later you can mount an ext4 drive from windows so you can share a common project dir, see https://devblogs.microsoft.com/commandline/access-linux-filesystems-in-windows-and-wsl-2/ for details.

- To see if you are running WSL 1 or 2 open a cmd prompt and type `wsl --list -v`
- To change from 1 to 2 do something like `wsl --set-version Ubuntu-16.04 2`