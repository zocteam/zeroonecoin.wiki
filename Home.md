# Welcome to the zeroonecoin wiki!

## To test latest 01coin sw, follow steps to build it:

```bash
cd ~
sudo rm -rf zeroonecoin
git clone https://github.com/zocteam/zeroonecoin
cd zeroonecoin
git checkout update-and-rebase-dash-0.12.2.3
./autogen.sh
./configure --with-gui=no
make
```
