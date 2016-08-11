Assuming you’ve already installed [Node.js](https://nodejs.org/), go to your terminal and create a directory to hold your bot's source code, and make that your working directory:
```bash
$ mkdir my-bot
$ cd my-bot
```

Use the `npm init` command to create a `package.json` file for your application:
```bash
$ npm init
```

Once you have a `package.json` set up, you can go ahead and install `vott-messenger`:
```bash
$ npm install vott-messenger --save
```
_The `--save` option automatically adds `vott-messenger` to the `dependencies` list in your application's `package.json` file._

#### Useful Resources

To learn more about npm's `package.json` file, go to https://docs.npmjs.com/files/package.json