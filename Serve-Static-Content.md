You can serve static content meant for public access directly without any routing or a middleware. This behaviour is similar to`express.static()` middleware.

1. First off, define a directory that contains the static content like this -
    ```javascript
    appExpress.static('public');
    ```

2. Now you can directly access the contents by visiting the file paths.

3. You can also exclude certain files, in case of sensitive content, or you use a middleware to handle a content - 
    ```javascript
    express.static('public', ['.env', /config/g]);
    ```