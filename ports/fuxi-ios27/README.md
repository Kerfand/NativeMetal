# NativeMetal (iOS arm64e) for fuxi

The NativeMetal driver bundle that r350 and later use instead of `NativeAdrenoMetal` + `metal2vulkan`.

1. Check out this branch (`fuxi-ios27`) as `work/ref/foxnm` of the workspace described in
   [UniXNU-fuxi](https://github.com/Kerfand/UniXNU-fuxi) (HANDOFF-fuxi-ios27.md). It is based on `port/marble-a725-ios18` of
   [FoXLinne/NativeMetal](https://github.com/FoXLinne/NativeMetal).
2. Copy this directory to `work/nm-ios` and `host/` to `work/nm-host` (the scripts use that workspace's paths;
   change them to yours). Mesa's NIR/ir3 libraries come from the `UniXNU` build.
3. `python3 work/nm-ios/build-fox.py`, then `zsh work/nm-ios/pack-fox.sh <round>`.

`fx-*.inc` are compiled into the bundle (backlight, BGRA framebuffer, landscape, auto-brightness, Weather's globe, probes).
`host/` builds `nmt`, which runs the AIR -> NIR -> ir3 translator on the Mac; `regress.py` compares an old and a new translator.
Metal libraries taken from iOS or from apps are not in this repository and must not be committed.

Known issue: some shaders of Weather (`custom_mesh_vert`) do not translate yet ("Cmp missing SSA operand"), and Weather hangs or ends.
