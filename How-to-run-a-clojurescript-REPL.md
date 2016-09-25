1. Download `cljs.jar` from https://github.com/clojure/clojurescript/releases
2. ```rlwrap java -jar cljs.jar -m cljs.repl.node```



# Playing with self-hosted clojurescript

```
(require '[cljs.js :as cljs :refer [js-eval eval-str empty-state]])
(def sta (empty-state))
(eval-str sta "(map inc [1 2 3])" "dontcare" {:eval cljs/js-eval :load identity} identity)
```