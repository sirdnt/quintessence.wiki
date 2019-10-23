## Visual Studio Code Tip & Trick

### Emmet
1. Child >
```div>p```
2. Class
```.container.nav``` ->
```html
<div className="container nav"></div>
```
3. Id
```#root``` -> 
```html
<div id="root"></div>
```
4. Attribute ```NavLink[id a]``` ->
```html
<NavLink id="" a=""></NavLink>
```

5. Group ```.container>(p{p1})+(p{p2})``` ->
```html
<div className="container">
    <p>p1</p>
    <p>p2</p>
</div>
```
6. Numbering ```p>strong{this index = $}*5``` ->
```html
<p>
    <strong>this index = 1</strong>
    <strong>this index = 2</strong>
    <strong>this index = 3</strong>
    <strong>this index = 4</strong>
    <strong>this index = 5</strong>
</p>
```
See more here [emmet cheat-sheet](https://docs.emmet.io/cheat-sheet/)