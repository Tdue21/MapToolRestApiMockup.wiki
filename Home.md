All comments on `maptool.yaml` will be here.
I'll link to other pages for more detail, if needed.
Feel free to add your comments inline.

I just glanced throw the yaml file but haven't actually loaded it in swagger yet.
I see [line 30](https://github.com/Tdue21/MapToolRestApiMockup/blob/31b1068b9f47aabd7fe31adf74486196d71cffc7/maptool.yaml#L30) says that `/data/{namespace}/list` is how a client obtains all of the elements available within a namespace.  Sounds good.

But then [line 57](https://github.com/Tdue21/MapToolRestApiMockup/blob/31b1068b9f47aabd7fe31adf74486196d71cffc7/maptool.yaml#L57) uses `/data/{namespace}/{item}`.  Doesn't that mean that we can't have an item named `list`?

>> [TDUE21]: Good point. Maybe `/data/{namespace}/items` and `/data/{namespace}/items/{item}` instead.

Maybe it's better to add another layer?  We could use `/data/{namespace}/item/{item}` and that way there's no conflict.  This doesn't cause the user any grief if they accidentally name something that matches our reserved list.

But is this a valid approach?  I've seen it done both ways, but without explanation.  Maybe when I've seen before, your approach was used because they _knew_ that none of the values could ever match `list`?  Looking for some opinions on this, for sure...!

I also see both `FileItem` and `FileItems` under `components`, but the latter isn't referenced anywhere.  I presume that's a placeholder for some future use.  But wouldn't the `.../list` path return a `FileItems` type?  I do see that `list` has a type of array with an `items` that references `FileItem`...?

>> [TDUE21]: I think `FileItems` is obsolete, I just forgot to remove it :D

> [TDUE21]: It was removed, just not committed :D