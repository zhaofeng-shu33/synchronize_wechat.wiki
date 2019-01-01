# php module
After cloning the library, you need initializing the submodules explicitly.
`test.php` also depends on [phpunit](https://phpunit.de/).

# wordpress database setup
the php codes interact with both the wechat server and local wordpress database.
If the codes are run from command line, you should specify the environment vairable `ABSPATH`, which points to the installation path of wordpress.

# test
install `phpunit` globally and run it at the repository root from shell.
```shell
phpunit tests
```
The testing process uses assets directory for cache.