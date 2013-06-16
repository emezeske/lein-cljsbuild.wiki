For Emacs the minor mode [cljsbuild-mode](https://github.com/kototama/cljsbuild-mode) is available. It will watch the build process and popup the compilation buffer if errors or warnings occur. 

It can be installed by typing ```M-x package-install RET``` and then entering **cljsbuild-mode**.

Once installed, launch a terminal with M-x term, enter the ```lein cljsbuild auto``` command and activate the cljsbuild-mode by typing ```M-x cljsbuild-mode```.