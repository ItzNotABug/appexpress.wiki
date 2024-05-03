Incorporate middleware to process requests:

1. Direct:
    ```javascript
    appExpress.middleware((request, response, log) => {
      log('Requested Path:', request.path);
    });
    ```

2. Using variable:
    ```javascript
    // middlewares/analytics.js
    export const analyticsMiddleware = (request, response, log, error) => {
      // Implement analytics logic here
      try {
          analyticsSingleton.log('path', request.path);
          log(`logged a ${request.path} to analytics!`);
      } catch (err) {
          error(`Error logging to analytics: ${err.message}`);
      }
    };
    
    // index.js
    import analytics from './middlewares/analytics.js';
    appExpress.middleware(analytics);
    ```

3. Exiting the Middleware chain:
    ```javascript
    appExpress.middleware((request, response, log) => {
      const { userJwtToken } = request.body;
      const isConsole = request.path.includes('/console');
    
      if (isConsole && !userJwtToken) {
          throw Error('No JWT Token found, aborting the requests.');
      }
    });
    ```

**Note: Middlewares are processed in the order they are added.**

---
**Limitations**: Middlewares in AppExpress are executed **before** executing your request/route handlers.
Currently these cannot be used to _intercept_, _update_ or _modify_ the response when you do `response.send` or similar calls.