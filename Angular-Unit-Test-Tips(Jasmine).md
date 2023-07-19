1. Prevent window.open to open a new tab
> `
>     spyOn(window, 'open');
>     component.download();
>     expect(window.open).toHaveBeenCalled();
> `