**Important: SpecDB will currently only build on nix-like operating systems, such as Linux and Mac, NOT Windows.** If you would like to add windows support, try creating a Batch equivalent of build/build.bash.

Although SpecDB has no server-side components, it still uses node.js and several npm packages to generate the static assets, so you will need to install Node.js and npm before continuing.

Once you've cloned the repo or whatever, run `npm i` from the newly cloned directory to install all npm packages. Then, you can run `npm run build` to build the project. By default, it will be in dev mode. If you do `npm run build production`, it will minify and compile js/css for production use.