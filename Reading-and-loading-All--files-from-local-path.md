you can get list of bitmap object or list of file object in `UI thread` but its not going to _display_ any of them because the `UI thread` dont have **knowledge** if any object there you wanna to access to _displayed_  some where so this you have 3 ways but i like this 2 ways 

## one

```java

// add object to ui thread

        viewHolder.image.post(new Runnable() {
            @Override
            public void run() {

              Bitmap bp = Vinci
                           .base(context)
                           .process()
                           .decodeFile(uri);

        viewHolder.image.setImageBitmap(bp)
            }
        });


```

## two 

```java

// load image Asynchonously

Vinci
           .base(context)
           .process()
           .decodeFile(uri, new AsyncBitmap<Bitmap>() {
               @Override
               public void onFinish(Bitmap object) {
                     viewHolder.image.setImageBitmap(object);
               }
           });

```

## three

use `Bundle`