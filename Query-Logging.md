As of version 0.3.0, CakeMonga now has query logging support.  To define logging callbacks, first create a class that extends the `CakeMonga\Logger\MongoLogger` class:

```php
namespace App\Logger\;
use CakeMonga\Logger\MongoLogger;

class CustomMongoLogger extends MongoLogger
{

}
```