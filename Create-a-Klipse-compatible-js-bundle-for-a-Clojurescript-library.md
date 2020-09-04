# Problem

I want to use a ClojureScript library called `my-lib` inside Klipse.
But `my-lib` is not self hosted compatible.

# Solution

Compile `my-lib` as a JavaScript bundle file named `<my_lib_bundle>.js` and include the Javascript file in the page where you run Klipse.

# How to compile?

When we compile `my-lib` as a JavaScript bundle, we need to omit namespaces that are already contained in Klipse (e.g `cljs.core`, `clojure.set` etc...).

The simplest way to generate a bundle from `my-lib` without the common namespaces with Klipse is to use the [modules flag of the ClojureScript compiler](https://clojurescript.org/reference/compiler-options#modules).

Here is the process:

1. Add this [file](https://github.com/viebel/klipse-clj/blob/master/src/klipse_clj/lang/clojure/bundled_namespaces.cljs) under your `src` folder and call it `klipse_bundle.cljs`
1. Add this [build file](https://github.com/viebel/klipse-clj/blob/master/build-js-bundle.edn) to your library.
1. Change the content of the file with the name of your library and the name of the main namespaces of your library.
1. Run this command `clj --main cljs.main --compile-opts build-for-klipse.edn --compile klipse-bundle`


