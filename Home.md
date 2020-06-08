Welcome to the **SimplifyImage** wiki!

## Installation

```
composer require jonasdamher/simplifyimage 
```

## Usage

```
require __DIR__ . '/vendor/autoload.php';

$simplifyImage = new Jonasdamher\Simplifyimage\Image();
```

### Starter template

Basic configuration to use the library.

```
require __DIR__ . '/vendor/autoload.php';

$simplifyImage = new Jonasdamher\Simplifyimage\Image();

$simplifyImage->path->set('public/images/users/');
$simplifyImage->nameImputFile('image_user');

$upload = $simplifyImage->upload();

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