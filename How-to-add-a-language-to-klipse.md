## Write a test page for your language

Take a look for instance at the [javascript test page](https://github.com/viebel/klipse/blob/master/resources/public/js-dbg.html)

## Create a namespace for your language

### register your language

## require the namespace you created

You need to require the namespace you just created from 3 files:

- src/klipse/run/all.cljs
- src/klipse/run/plugin/plugin.cljs
- src/klipse/run/plugin_prod/plugin.cljs

## add an entry for your language in [plugin test page](https://github.com/viebel/klipse/blob/master/resources/public/plugin-dev.html)