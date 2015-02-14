## Sharing compiler parameters

You can share common parameters of ClojureScript compiler by placing them in a leiningen profile. Note that while cljsbuild accepts 2 forms of build sequences ```[{:id "a-build-id" ...}]``` and ```[:a-build-id {...}]``` to override build parameters you should use map form. If you specify builds as list then builds from mix-in profiles will be added to resulting profile.
First example - mix-in profile with common parameters for "main" build:
```clojure
(defproject ......
 :profiles
 {:cljs-shared ; Common parameters are in this profile
  {:cljsbuild
   {:source-paths ["src-cljs"]
    :compiler {:asset-path "/js"}}}

  :dev
  [:cljs-shared ; Mix-in common parameters
   {:cljsbuild ; Development parameters
    {:optimizations :whitespace}}]

  :uberjar
  [:cljs-shared ; Mix-in common parameters
   {:cljsbuild ; Release parameters
    {:optimizations :advanced}}]
  })
```

Second example - override default parameters (development parameters by default, optimizations for uberjar):
```clojure
(defproject ......
 :cljsbuild {:builds {:main
   {:source-paths ["src-cljs"]
    :compiler {:asset-path "/js"
               :optimizations :whitespace}}}

 :profiles
 {:uberjar
  [:cljs-shared ; Mix-in common parameters
   {:cljsbuild {:builds {:main ; Release parameters
    {:optimizations :advanced}}}}]
  })
```
