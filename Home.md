-

### Frequently asked questions

***

**I get the following error: "Your server doesn't allow remote HTTP requests using wp_remote_get. You will have to visit this page manually to update which blocks are used on each page.". What should I do?**

Multiple content blocks checks to see what blocks you want to use by visiting that page and initializing what blocks are requested. Because you just visit the page in the admin panel, it makes an HTTP request to visit the front end programmatically. When your server doesn't support that, it shows that error.

This means you can visit the page in the front-end, and the blocks should appear in the back-end, or you can try different server settings. If you don't know how to do that, you should contact your hosting provider.

For more information about the WordPress function we use to do this: http://codex.wordpress.org/Function_API/wp_remote_get.

***
