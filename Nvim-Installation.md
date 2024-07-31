This part of the wiki is just to shocase how to install nvim if you are having any trouble with it, it should already be install after running the script but in case it's not here you have your guide.

```
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux64.tar.gz
```
```
sudo rm -rf /opt/nvim
```
```
sudo tar -C /opt -xzf nvim-linux64.tar.gz
```
```
export PATH="$PATH:/opt/nvim-linux64/bin"
```

That should already install the last version of nvim you are good to go from here however wait a sec lets install Nvchad in order to improve a little bit our nvim lets see what command we need.

```
git clone https://github.com/NvChad/starter ~/.config/nvim && nvim
```
