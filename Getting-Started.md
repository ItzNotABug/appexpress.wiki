**Install from `NPM`** -

```shell
npm install @itznotabug/appexpress
```

**Initialize**

Create a new instance of `AppExpress`:

```javascript
import AppExpress from '@itznotabug/appexpress';

const appExpress = new AppExpress();
```

**Important**: Now attach it to the function entrypoint :

```javascript
export default async (context) => await appExpress.attach(context);
```