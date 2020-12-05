Vimtex version 2 implements its own syntax plugin. This has the side effect that it breaks compatibility with configuration/plugins that depend on the groups defined by the built-in syntax plugin that ships with Vim/neovim.

The following is a listing that one may use to avoid these incompatibilities:

```vim
hi link texMathZoneG texMathRegionEnv
hi link texMathZoneGS texMathRegionEnvStarred
hi link texMathZoneW texMathRegion
hi link texMathZoneX texMathRegionX
hi link texMathZoneY texMathRegionXX
hi link texMathZoneZ texMathRegionEnsured

hi link texStatement texCmd
```