Some tip & trick in javascript

### Import and export  
#### Named Export  
do export
```js
export const MyFunction = () => {}
export const MyConst = 'const'
```
do import
```js
import {MyFunction, MyConst} from './myfile.js'
```
or
```js
import * from './myfile.js'
```
#### Default Export
```js
const App = () => {}
export default App;
```
do import
```js
import MyApp from './app.js'
```
*the naming in import is independent in export so we can do what ever name we prefer*  
see more [here](https://developer.mozilla.org/vi/docs/Web/JavaScript/Reference/Statements/export)