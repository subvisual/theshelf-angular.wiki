## Launch development server

The browser will automatically be opened and directed to the browser-sync proxy address.  
When the server is up it will be serving files from the `/build` directory. Any changes in the `/app` directory will be automatically processed by Gulp and the changes will be injected to any open browsers pointed at the proxy address.

    gulp dev

Source maps are disabled by default, to enable them add the `debug` flag

    gulp dev --debug

## Prepare assets for production

The production task does not fire up the express server, and won't provide you with browser-sync's live reloading. Simply use `gulp dev` during development

    gulp prod

---

More details in [Organization](http://github.com/groupbuddies/theshelf-angular/wiki/Organization)