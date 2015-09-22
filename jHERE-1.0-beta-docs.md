# jHERE 

>Maps made easy



## jHERE(element, options) 

Creates an instance of jHERE. The "new" is not required.




### Parameters

- **element** `Element`   DOM element where the map will be shown
- **options** `Object`   options for the map




### Examples

```javascript
var map = jHERE(document.querySelector('#map'), {zoom: 14, center: {lat: 52.5, lng: 13.3}});
```


### Returns


- `Object`   the instance of jHERE




## JH.center(newCenter, animate) 

Sets the center of the map




### Parameters

- **newCenter** `Object`   the new center of the map (lat, lng)
- **animate** `boolean`   an optional flag to enable and disable animations when recentering




### Examples

```javascript
//Sets the new center with animation
map.center({lat: 52.1, lng: 13.23}, true)

//Sets the new center without animation
map.center({lat: 52.1, lng: 13.23}, false)
```


### Returns


- `Object`   the instance of jHERE for chainability




## JH.zoom(newZoomLevel, animate) 

Sets the zoom level of the map




### Parameters

- **newZoomLevel** `Number`   the zoom level
- **animate** `boolean`   an optional flag to enable and disable animations when chaging zoom level




### Examples

```javascript
//Sets the zoom to 13 with animation
map.zoom(13, true)

//Sets the zoom to 3 with animation
map.zoom(3, false)
```


### Returns


- `Object`   the instance of jHERE for chainability




## JH.type(type, layer) 






### Parameters

- **type** `string`   
- **layer** `string`   




### Returns


- `Object`   the instance of jHERE for chainability




## JH.marker(coord, options) 

Adds a new marker to the map




### Parameters

- **coord** `Object`   the coordinates where the marker will be added
- **options** `Object`   options for the marker




### Examples

```javascript
//Creates a new simple marker
map.marker({lat: 52.1, lng: 13.23})
```


### Returns


- `Object`   the instance of jHERE for chainability




## JH.nomarkers() 

Removes all the markers from the map






### Examples

```javascript
map.nomarkers();
```


### Returns


- `Object`   the instance of jHERE for chainability




*Documentation generated with [doxdox](https://github.com/neogeek/doxdox).*
