Let's say that you want to integrate a language named `lingvo` into Klipse.

## Write a test page for your language

Write a test page `resources/public/lingvo-dbg.html` for your language.

Take a look for instance at the [lua test page](https://github.com/viebel/klipse/blob/master/resources/public/lua-dbg.html)

## Create a namespace for your language

1. Create a namespace `klipse.lang.lingvo`
2. Inside the namespace, call:
```clojure
(def opts {:editor-in-mode "text/lingvo" ;; the codemirror mode that fits your language
           :editor-out-mode "text"
           :eval-fn eval ;; the function that evals code in your language
           :external-scripts [(codemirror-mode-src "lingvo") lingvo-standalone-url] ;; the url of lingvo standalone javascript file 
           :comment-str "--"})

(register-mode "lingvo" "selector_lingvo" opts)
```

Take a look for instance at https://github.com/viebel/klipse/blob/master/src/klipse/lang/oblivion.cljs or any other namespace under https://github.com/viebel/klipse/blob/master/src/klipse/lang/oblivion.cljs

## require the namespace you created

You need to require the namespace you just created from 3 files:

- src/klipse/run/all.cljs
- src/klipse/run/plugin/plugin.cljs
- src/klipse/run/plugin_prod/plugin.cljs
