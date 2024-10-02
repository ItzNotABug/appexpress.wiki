First of all, set up the views directory -
```javascript
appExpress.views('views');
```

### Using static resources

1. Serve static HTMLs:
```javascript
// make sure to add correct content-types.
appExpress.get('/', (request, response) => response.binary('index.html'));
```

2. Serve HTML from `string`:
```javascript
const htmlString = '...';
appExpress.get('/', (request, response) => response.text(htmlString, 200, 'text/html'));
```

### Using View Engines

1. After setting up the views directory, add a view engine -
Note: Supported out of the box engines are `hbs`, `ejs`, `pug`.

```javascript
import ejs from 'ejs';
import pug from 'pug';
import hbs from 'express-hbs';

appExpress.engine('ejs', ejs);
appExpress.engine('pug', pug);
appExpress.engine('hbs', hbs.express4());
```

2. Rendering content -
```javascript
res.render('index', { title: 'AppExpress' });
```

**Note**: If you have multiple engines registered, make sure to use the file name with extension like -
```javascript
res.render('index.ejs', { title: 'AppExpress' });
```

### Custom View Engines

You can register custom view engines too.

1. First register the render logic, example -

    ```javascript
    appExpress.engine('md', (filePath, options, callback) => {
      fs.readFile(filePath, (error, content) => {
        if (error) return callback(error);
        let rendered = content
          .toString()
          .replace(/%([^%]+)%/g, (match, key) => {
            return (
              key
              .split('.')
              .reduce((acc, k) => acc && acc[k], options) || match
            );
          });
    
        rendered = showdownConverter().makeHtml(rendered);
    
        return callback(null, rendered);
      });
    });    
    ```

2. Render it as previous -
    ```javascript
    res.render('index.md', { title: 'AppExpress' });
    ```