## Enable debug mode

To get Munkireport to be more verbose about errors, add the following line to `.env`

```sh
DEBUG=TRUE
```

## Blank listings page

After an upgrade some/all listings pages are empty. This could be caused by an upgrade to the datatables javascript framework. Clear local storage to fix the caching issue.

Open a [javascript console](http://www.wickedlysmart.com/hfjsconsole/) in your browser and type:

```
localStorage.clear()
```

Another option is to hold ⇧ (Shift) and click reload.