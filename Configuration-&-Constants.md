The following constants are available for you to define in `wp-config.php`:

#### `WP_ENCRYPT_KEY`

The `Utils::encrypt()` and `Utils::decrypt()` helpers use the `SECURE_AUTH_KEY` in `wp-config.pgp` by default. You may specify an alternate salt by defining:

```
define( 'WP_ENCRYPT_KEY', 'random_string' );
```

If you need a random string, visit the [salt](https://api.wordpress.org/secret-key/1.1/salt/) page or throw an [MD5](http://md5.my-addr.com/online_random_md5_hash_generator-and-md5_random_hash.php) in there.