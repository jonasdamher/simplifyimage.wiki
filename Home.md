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

### Starter template

Basic configuration to use the library.

```
require __DIR__ . '/vendor/autoload.php';

$libimagephp = new Jonasdamher\Libimagephp\Image();

$libimagephp->path->set('public/images/users/');
$libimagephp->nameImputFile('image_user');

$upload = $libimagephp->upload();

```

What does the variable $upload return to you if it successful? 

For example.

```
[
  "valid" => true,
  "filename" => "myImage.png",
  "errors" => []
]
```

What does the variable $upload return to you if it fails? 

For example.

```
[
  "valid" => false,
  "filename" => null,
  "errors" => [
    0 => "Dont exist path, your path is (public/images/users/)."
  ]
]
```
