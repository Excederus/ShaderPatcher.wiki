# Purpose


ExampleMod can create the file `block.examplemod.yaml` in `~/assets/examplemod/shaderpatcher/transforms/` with this content:
```yaml
waving:
  grass:
    tall:
      - ":half=lower"
      - ":half=upper"
translucent:
  glass:
    - ""
    - "_pane"
emissive:
  candle:
    - ":lit=false:candles=1~4"
    - ":lit=true:candles=1~4"
```