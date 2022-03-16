# Classes

## Basic used Classes

### StickerWallManager

```javascript
let wall:StickerWallManager = new StickerWallManager( );

wall.loadFromJSON( `{
    "nodes": [],
    "attachments": [],
    "view": { }
  }` );

let qouteNote:PinLinkQoute = new PinLinkQoute( 0, 0, "temp-id" );
wall.addPinNode( qouteNote )
```

### PinFolder

```javascript
let wall:StickerWallManager = new StickerWallManager( );
let folder:PinFolder = new PinFolder( ).loadFromJSON( `{
  "nodes": [],
  "attachments": [],
  "view": { }
}` );

wall.deployNewFolder(
  folder, // New Display Content
  true // Cleanup old Event Handlings
);
```

### Pins

```javascript

```


### Anker

```javascript

```


### Attachments
(with ankers...)

```javascript

```


#### Connection

```javascript

```


#### PinNodes Grouping

(not implementated...)
