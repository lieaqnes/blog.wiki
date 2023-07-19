1. Prevent window.open to open a new tab. **Do not use [callThrough](https://jasmine.github.io/api/edge/SpyStrategy.html#callThrough).**

```
    spyOn(window, 'open');
    component.download();
    expect(window.open).toHaveBeenCalled();
```