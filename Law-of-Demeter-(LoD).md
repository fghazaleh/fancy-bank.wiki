### Tell, Don't Ask:

> Profile class depend on Profile class
```php
class User {
  public function getProfile(){...}
}
```
> Profile class depend on Photo class
```php
class Profile {
  public function getPhoto(){...}
}
```
> Photo class
```php
class Photo {
   public function getPhotoPath(){...}
}
``` 
* The client used to get photo path for example:
```php
 
$user = new User(new Profile(new Photo('/images/some-image.png')));
echo $user->getProfile()->getPhoto()->getPhotoPath();
``` 
