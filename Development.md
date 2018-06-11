# Clone
```bash
git clone https://github.com/inuits/ux-tracking-library.git
cd ux-tracking-library
```

# Build
Building requires the [Browserify](http://browserify.org/) package
```bash
npm install browserify -g
```

Then build the bundle.js from script.js
```bash
browserify script.js -o bundle.js
```

## Develop
For developing with a file watcher to automatically build the bundle.js you can use `inotify-tools`
```bash
while inotifywait -e close_write .; do 
    browserify script.js -o bundle.js; 
done
```
