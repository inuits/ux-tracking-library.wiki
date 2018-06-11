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

#### Filewatcher
The above process of making a bundle while developing can be slow and time consuming. One way of working around this issue is to implement a file watcher, which would automatically bundle your script with browserify.  

One way of doing this is by using the `inotify-tools`: 

```bash
while inotifywait -e close_write .; do 
    browserify script.js -o bundle.js; 
done
```
This script will wait for every time you close or write to a file in the project. When that happens, it will automatically bundle your script.
