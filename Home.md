Welcome to the wechat_synchronize_to_wordpress wiki!

# File Description

* `synchronize_wechat.php`: wordpress plugin setting files, initialize the menu and api calling.
* `setting-page.php`: frontend page, included by `synchronize_wechat.php`.
* `synchronize_api.php`: library files, included by `synchronize_wechat.php`, logic about wechat api.
* `insert_by_url.php`: library files, included by `synchronize_wechat.php`, logic about fetching wechat webpage.

# Current Status

Tencent never releases the structure of the wechat posts. Many third party services get it by hacking.
The problem is that the structure of the posts change with time. The developer should keep with the time.

* The video feature depends on tencent video api, which is not implemented yet.
* For an official account **mzxlhn**, there are about 460 articles. The plugin fails for some articles. 
If the failure reason is *timeout*, you can copy the url to the textarea and manually update the article. 
The failed reason varies. For very old posts, some pictures are provided by third party website, not tencent image server.
And the website may break out.
* The visit to WeChat article server can not be too frequent. Otherwise, the ip is blocked by tencent server.
