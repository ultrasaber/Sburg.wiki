The documentation is a lie. They use the `mapScale` argument in the source code rather than `scale`. This will break your custom collision maps if you use a scale other than 25%.

The right way to do it:
```
<room name='firstRoom' walkableMap='firstRoomMap' mapScale='1'>
  (stuff)
</room>
```

Cheers, WP.