There are a few differences between [glkapi.js](https://github.com/erkyrath/glkote/blob/master/glkapi.js) and the [C Glk API](http://eblong.com/zarf/glk/glk-spec-074.html).

# Array parameters

When a function needs an array the C API takes a pointer and a length. One example is `glk_request_line_event`.

```
void glk_request_line_event( winid_t win, char *buf, glui32 maxlen, glui32 initlen );
```

GlkApi instead takes only one parameter, which is an array of maxlen length. This can be a typed array, or a normal array.

```
glk_request_line_event_uni( mainwin, Array( len ), initlen );
glk_request_line_event_uni( mainwin, new Uint32Array( len ), initlen );
```

# glk_fileref_create_by_prompt

The C API version of `glk_fileref_create_by_prompt` is synchronous: you call it, and (from the perspective of your code) immediately get back the response.

The GlkApi version is asynchronous: control will be passed to GlkOte, and once the file reference has been created `VM.resume()` will be called again.

If you are using Quixe or another GiDispa based VM then this difference will probably not affect you. If you are using GlkApi by itself or you want the fref object rather than just the id number which GiDispa provides, then (for now) you will need to use [this modified version of glkapi.js](https://github.com/curiousdannii/glkote/commit/698150d21d80). It adds a fake event and returns the fref object as one of the RefStruct values. For an example of how to use this, see [ifvms.js](https://github.com/curiousdannii/ifvms.js/blob/fb9ed5b5a521cc184ce90187f77692fc961f96a4/src/zvm.js#L107).