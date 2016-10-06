As of version 0.3.0, CakeMonga now has query logging support.  To define logging callbacks, first create a class that extends the `CakeMonga\Logger\MongoLogger` class:

```php
namespace App\Logger;
use CakeMonga\Logger\MongoLogger;

class CustomMongoLogger extends MongoLogger
{

}
```

The MongoLogger has eight callback functions that can be overridden with custom behaviors to define how your logger works:

```php
class MongoLogger
{
    public function onQuery(array $server, $arguments, array $query_options);
    public function onInsert(array $server, array $document, array $write_options, array $protocol_options);
    public function onDelete(array $server, array $write_options, array $delete_options, array $protocol_options);
    public function onUpdate(array $server, array $write_options, array $update_options, array $protocol_options);
    public function onBatchInsert(array $server, array $write_options, array $batch, array $protocol_options);
    public function onReply(array $server, array $message_headers, array $operation_headers);
    public function onGetMore(array $server, array $info);
    public function onKillCursor(array $server, array $info);
}
```