```bash
mkdir -p blinkstick-node/node_modules

cd blinkstick-node

npm install usb

git clone http://github.com/arvydas/blinkstick-node blinkstick

cd blinkstick
```

Run example:

```bash
node examples/blink/blink.js
``` 

# Documentation

http://yui.github.io/yuidoc/

```bash
cd blinkstick-node/node_modules
yuidoc --server 5000 blinkstick
```
