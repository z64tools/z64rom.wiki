# rom/actor/

## Naming
rom/actor/<b>0xXXXX-</b>ActorName/

## Content
- *.zovl
- config.cfg

### config.cfg

Actor config is generated automatically so user does not need to touch it.

```ini
# Poe
vram_addr       = 0x80ADDD50
init_vars       = 0x80AE1A54
alloc_type      = 0
```

# src/actor/

## Naming
src/actor/<b>0xXXXX-</b>ActorName/

## Content
- *.c
- *.h
- [make.cfg](https://github.com/z64tools/z64rom/wiki#makecfg)

Src directory is required to have atleast one `*.c` file in order to compile.