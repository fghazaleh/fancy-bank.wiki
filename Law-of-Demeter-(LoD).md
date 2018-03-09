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
* The client used to get photo path and broken the LoD, for example:
```php
 
$user = new User(new Profile(new Photo('/images/some-image.png')));

if ( $user->getProfile() && $user->getProfile()->getPhoto() ){
   echo $user->getProfile()->getPhoto()->getPhotoPath();
}
``` 
> NOW!!, Refactor the classes to hide the coupling of chain.
```php
class User {
  ...
  public function getPhotoPath(){
     if ( $this->profile ){
         return $this->profile->getPhotoPath();
     }
  }
}
```

```php
class Profile {
  ...
  public function getPhotoPath(){
     if ( $this->photo ){
        return $this->photo->getPhotoPath(); 
     }
  }
}
```

* NOW!! The client after refactor we use the same above example:

```php 
$user = new User(new Profile(new Photo('/images/some-image.png')));

echo $user->getPhotoPath();
``` 

