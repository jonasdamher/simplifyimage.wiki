Other optional functions

## Maximum allowed size

Specify the maximum size of the image, must be specified in bytes, by default *2097152 bytes* (2 MB).

```
$libimagephp->maxSize(1048576);
```

## Scale

Image scale (2 parameters, width and height).

By default the width is equal to height, if specify only width.

```
$libimagephp->scale->set(200, 320);
```

## Contrast

Specify contrast of the image.

Options:

* low
* medium 
* high

```
$libimagephp->contrast->set('low');
```

## Conversion

Transform image to another format.

Options:

* webp
* png 
* jpeg

```
$libimagephp->conversion->set('webp');
```

## Crop

**Shape**

Image clipping shape.

Options:

* square
* circle
* h_rectangle 
* v_rectangle

```
$libimagephp->crop->shape->set('square');
```

**Position**

Specify crop position of the image (Experimental).

Default option is center.

Options:

* center
* left
* right
* top
* topLeft
* topRight
* bottom
* bottomLeft
* bottomRight

```
$libimagephp->crop->position->set('right');
```

## Image required

Specify that the image is required.

```
$libimagephp->required();
```

## Prefix name

Specify prefix in image name, example "user-myImage.png".

```
$libImage->prefixName('user-');
```