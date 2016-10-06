## Introduction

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

There are a few different ways to instantiate your logger.  If using the ConnectionManager, you can define the class name of your logger attached to the 'logger' key inside of the connection's Datasource configuration.  This will cause all connections created through `ConnectionManager::get()` to be built with that logger.

```php
// In project_root/config/app.php: 
$config = [
    'Datasources' => [

        'default' => [
            // ... Default SQL Datasource
        ],

        'mongo_db' => [
            'className' => 'CakeMonga\Database\MongoConnection',
            'logger' => 'App\Logger\CustomMongoLogger'
        ]
    ]
];

// In your application:
$connection = ConnectionManager::get('mongo_db'); // Connection already has CustomMongoLogger!
```

Alternatively, you can set a custom logger class on the $connection class at runtime, but this must be BEFORE the `connect()` method is called, as the logger is registered with the stream context on connection.

```php
$mongodb = ConnectionManager::get('mongo_db');
$secondary_logger = new SecondaryMongoLogger();
$mongodb->logger($secondary_logger);
$mongodb->logQueries(true);
$connection = $mongodb->connect();
```

## Defining Callbacks

### onQuery(array $server, $arguments, array $query_options)

Defines a callback for whenever the MongoDB instance is queried.  

Official PHP documentation for this callback not available.

#### Arguments

_array $server_
An array containing the basic information about the server that was picked.

| key              | value                                                              |
|------------------|--------------------------------------------------------------------|
| hash             | server hash, example: localhost:27017;-;X;56052                    |
| type             | Node type (primary/secondary/mongos/arbiter): 2                    |
| max_bson_size    | The maximum BSON Size over the wire this node accepts: 16777216    |
| max_message_size | The maximum Message Size over the wire this node accepts: 48000000 |
| request_id       | The request identifier for this message: 42                        |



### onInsert

### onDelete

### onUpdate

### onBatchInsert

### onReply

### onGetMore

### onKillCursor