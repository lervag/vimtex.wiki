Skim Perference => PDF-TeX Sync Support

- Install with brew's pip3 and `pip3 install neovim-remote`.
- Download [skim2nvim](https://raw.githubusercontent.com/znculee/dotfiles/master/bin/skim2nvim) and `chmod +x /path/to/skim2nvim`.
- Skim Perference => PDF-TeX Sync Support
  - Preset: Custom
  - Command: /path/to/skim2nvim
  - Arguments: "%file" %line
- Run nvim in shell: `nvr -s`.
- Hold down the Shift and Apple key and click on a point in the PDF document.