Because WebAudio is object oriented (We don't use indexes to run code) and much more advanced, this guide is here to help you convert your ``Streamcore`` contraptions to ``WebAudio``

## Playing a stream parented to a prop

```golo
# StreamCore
E:streamStart(1, "<URL>")
```

```golo
# WebAudio
local Stream = webAudio("<URL>")
Stream:setParent(E) # or use parentTo
Stream:play()
```

## Modifying an existing stream (Setting Volume to 50%)

```golo
# StreamCore
streamVolume(1, 0.5)
```

```golo
# WebAudio
Stream:setVolume(50)
Stream:update()
# If we are not calling :play() or :pause(), the data is not immediately updated.
# We call :update() to manually send this new volume information to the client.
```

For everything WebAudio can do but StreamCore can't, see the ``Features`` page