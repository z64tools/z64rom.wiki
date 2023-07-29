# rom/effect/

## Naming
rom/effect/<b>0xXXXX-</b>EffectName/

## Content
- *.zovl
- config.cfg

### config.cfg

Effect config is generated automatically so user does not need to touch it.

```ini
# Sparkle
vram_addr       = 0x809AA810
init_vars       = 0x809AAE00
```

# src/effect/

## Naming
src/effect/<b>0xXXXX-</b>EffectName/

## Content
- *.c
- *.h
- [make.cfg](https://github.com/z64tools/z64rom/wiki#makecfg)

Src directory is required to have atleast one `*.c` file in order to compile.