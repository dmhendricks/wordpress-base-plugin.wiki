# Introduction

Welcome to the wiki page for [wordpress-base-plugin](https://github.com/dmhendricks/wordpress-base-plugin).

_I am adding to this as I can. More to come._

# Usage Examples

## Caching

The caching class is intended to make it easy to reduce database calls and other resource-intensive operations.

* If object caching is enabled and the key exists, it will be return from cache.
* If either of the above are not true, it will fetch and return the current value.

#### Simple Example

```
$my_option = Cache::get_object( '_cache_key_name', function() {
  return get_option( '_my_option_name' );
});
```

#### Carbon Fields Example

```
$my_option = Cache::get_object( '_cache_key_name', function() {
  return carbon_get_theme_option( self::$prefix . '_my_option_name );
});
```

Additionally, the Plugin class contains a wrapper for retrieving Carbon Fields values:

```
$my_option = $this->get_plugin_option( '_my_option_name' );
```

#### Flushing the Cache

There is also a `Cache::flush()` function that you can use to clear the cache when the "Save Changes" button (or anywhere appropriate, such as on posts and pages). Example:

```
add_action('carbon_fields_theme_options_container_saved', array( '\\VendorName\\MyPlugin\\Cache', 'flush' ) );
```

#### Testing

An easy way to test object caching locally is to install [Local by FlyWheel](https://local.getflywheel.com/) (which loads sites in virtual machines and also includes [Redis](https://redis.io/)) and:

1. Create a new site.
2. Install and activate the [Redis Object Cache](https://wordpress.org/plugins/redis-cache/) plugin.
3. Click the **Enable Object Cache** button in Settings > Redis.

You can now enable/disable/flush the cache and test to make sure that everything is functioning as expected.