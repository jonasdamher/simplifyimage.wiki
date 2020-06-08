Other optional functions

## Maximum allowed size

Specify the maximum size of the image, must be specified in bytes, by default *2097152 bytes* (2 MB).

```
$simplifyImage->maxSize(1048576);
```

## Scale

Image scale (2 parameters, width and height).

By default the width is equal to height, if specify only width.

```
$simplifyImage->scale->set(200, 320);
```

## Contrast

Specify contrast of the image.

Options:

* low
* medium 
* hight

```
$simplifyImage->contrast->set('low');
```

## Conversion

Transform image to another format.

Options:

* webp
* png 
* jpeg

```
$simplifyImage->conversion->set('webp');
```

## Crop

**Shape**

Image clipping shape.

Options:

* square
* circle
* horizontalRentangle
* verticalRectangle

```
$simplifyImage->crop->shape->set('square');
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
$simplifyImage->crop->position->set('right');
```

## Image required

Specify that the image is required.

```
$simplifyImage->required();
```

## Prefix name

Specify prefix in image name, example "user-myImage.png".

```
$simplifyImage->prefixName('user-');
```