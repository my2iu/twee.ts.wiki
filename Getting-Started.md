# Getting Started with Twee.ts

Twee.ts is designed so that you do not need a special compiler program to create your game. A Twee.ts game is a webpage that will assemble its parts and run itself automatically when you open it a web browser.

A Twee.ts webpage is normally run from the Internet. When you are working directly with the Twee.ts files stored on your local computer though, your web browser may need to be specially configured to let Twee.ts run.

- Internet Explorer (versions 9+) does not need any changes
- Chrome needs to be started with the `--allow-file-access-from-files` option
- other web browsers will not run the Twee.ts game unless the Twee.ts files are served from a web server. [Mongoose](https://github.com/cesanta/mongoose) is a small light-weight web server that can be used for this purpose.

Then, you can open the `game.html` file in your web browser and your Twee.ts game will start. Writing your game involves modifying the contents of this `game.html` file.