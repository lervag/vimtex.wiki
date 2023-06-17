Configure Skim as follows:

**Settings (CMD+') --> Sync**:
```
PDF-Tex Sync Support:

Preset: Custom
Command: nvim
Arguments: --headless -c "VimtexInverseSearch %line '%file'"
```
![image](https://github.com/lervag/vimtex/assets/29279079/79cb8031-1b16-48e3-bb8d-e316a66d00ca)

Use CMD+SHIFT+Left Click to perform a backward search on the text under the cursor in a Skim instance initiated from neovim.