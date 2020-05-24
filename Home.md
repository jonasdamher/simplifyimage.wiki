Welcome to the libimagephp wiki!

## Installation

```
composer require jonasdamher/libimagephp
```

## Usage

```
require __DIR__ . '/vendor/autoload.php';

$libimagephp = new Jonasdamher\Libimagephp\Image();
```

### Basic functions

Specify the path where the images will be saved.

```
$libimagephp->path->set('public/images/users/');
```

Specify input name of the form.

```
$libimagephp->nameImputFile('image_user');
```

Upload image.

```
$upload = $libimagephp->upload();
```