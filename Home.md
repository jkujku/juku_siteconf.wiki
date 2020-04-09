> This is what the frontend plugin of the extension shows.
> MyValueMapper just removes all non-numbers.

## With aspects

```
routeEnhancers:
  filter:
    type: Plugin
    routePath: '/filter/{param0}/{param1}/{param2}'
    namespace: 'tx_jukusiteconf_myplugin'
    defaults:
      param0: ''
      param1: ''
      param2: ''
    aspects:
      param0:
        type: MyValueMapper
      param1:
        type: MyValueMapper
      param2:
        type: MyValueMapper
```	

* WORKS: /testpage
* WORKS: /testpage/filter/13/17/19
* WORKS: /testpage/filter/13/xx17/19
* PAGE NOT EXISTS ERROR: /testpage/filter/13//19
* WORKS: /testpage/filter/13/17
* WORKS: /testpage/filter


## With requirements

```
routeEnhancers:
  filter:
    type: Plugin
    routePath: '/filter/{param0}/{param1}/{param2}'
    namespace: 'tx_jukusiteconf_myplugin'
    defaults:
      param0: ''
      param1: ''
      param2: ''
    requirements:
      param0: '[0-9]{0,3}'
      param1: '[0-9]{0,3}'
      param2: '[0-9]{0,3}'
```	

* WORKS: /testpage
* CHASH ERROR: /testpage/filter/13/17/19
* CHASH ERROR: /testpage/filter/13//19
* CHASH ERROR: /testpage/filter/13/


## With aspects and requirements

```
routeEnhancers:
  filter:
    type: Plugin
    routePath: '/filter/{param0}/{param1}/{param2}'
    namespace: 'tx_jukusiteconf_myplugin'
    defaults:
      param0: ''
      param1: ''
      param2: ''
    requirements:
      param0: '[0-9]{0,3}'
      param1: '[0-9]{0,3}'
      param2: '[0-9]{0,3}'
    aspects:
      param0:
        type: MyValueMapper
      param1:
        type: MyValueMapper
      param2:
        type: MyValueMapper
```	

* WORKS: /testpage
* RESULT IS param0="131719" ?!? /testpage/filter/13/17/19
* RESULT IS param0="1319" ?!? /testpage/filter/13//19

## My "solution" seems to be an hack?

This works only if the parameters are excludes from cHash. And it does not work with the ValueMapper.

```
// LocalConfiguration.php: 
'FE' => ['cacheHash' => ['excludedParameters' => [
  'tx_jukusiteconf_myplugin[param0]', 
  'tx_jukusiteconf_myplugin[param1]',
  'tx_jukusiteconf_myplugin[param2]'
]]]
```

```
routeEnhancers:
  filter:
    type: Plugin
    routePath: '/filter/{ param0}/{ param1}/{ param2}'
    namespace: 'tx_jukusiteconf_myplugin'
    defaults:
      param0: ''
      param1: ''
      param2: ''
    requirements:
      param0: '[^\/]{0,}'
      param1: '[^\/]{0,}'
      param2: '[^\/]{0,}'
```	

* WORKS: /testpage
* WORKS: /testpage/filter/13/17/19
* WORKS (but no value mapping): /testpage/filter/13/xx17/19
* WORKS: /testpage/filter/13//19
* WORKS: /testpage/filter/13/17
* WORKS: /testpage/filter 