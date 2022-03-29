### CMS Integration
CMS Name | CMS Version| Link | Author
-|-|-|-
e107 | v2.3+ | [Download](https://e107.org/plugins/?id=967) | [@Jimmi08](https://github.com/Jimmi08)
PHPBB | v3.2+ | [Download](https://github.com/impossibleartist/phpBB_LGSL) / [Mirror](https://drive.google.com/file/d/12Wl9OKtGlDMKX4x22hGUVXsAkmisR2yE/view?usp=sharing) | [@impossibleartist](https://github.com/impossibleartist)

### As library
1. [Download ZIP](https://github.com/tltneon/lgsl/archive/master.zip) and extract or download via Composer: `composer require tltneon/lgsl`
2. Include `lgsl_class.php` and query data from server using `lgsl_query_live(protocol, ip, connect_port, query_port, software_port, flags)` function, where:<br /><br />
**protocol** - _server query protocol_, <br />
**ip** - _your server ip_, <br />
**connect_port** - _server connection port_, <br />
**query_port** - _server query port_, <br />
**software_port** - _server software port (mostly equal to 0)_, <br />
**flags** - _"s" for main info, "e" for extra data and settings, "p" for players data, "c" for cached data_.<br /><br />
**Example of using LGSL:**<br />
```php
<?php
  include('lgsl/lgsl_files/lgsl_class.php');
  $result = lgsl_query_live('urbanterror', '176.9.28.206', 27971, 27971, 0, "sep");
  print_r($result); // there is will be an array of result of querying
?>
```

### Examples

#### Laravel: https://github.com/tltneon/lgsl/issues/94#issuecomment-1038129731
***

#### Outdated (need to upgrade)
CMS Name | CMS Version | Link | Author
-|-|-|-
PHPNuke | v8 | [Download](https://drive.google.com/file/d/1S7BLFIKuoV_rZe50gtL1qhysnZdXkB9j/view?usp=sharing) | Richard Perry
e107 | v0.7 | [Download](https://drive.google.com/file/d/1qHjWKHyseW3--60CauBnagQ4NpwEulR4/view?usp=sharing) | Richard Perry
Joomla | v2 | [Download](https://drive.google.com/file/d/1B535xu8uqaGInuulkhCW6cC2uOh2XSMj/view?usp=sharing)  | Richard Perry
Drupal | v6 | [Download](https://drive.google.com/file/d/1JqtSAC_kWYXDzsdF64I53yjSgjqEdjz3/view?usp=sharing) | Richard Perry
IPB | v3 | [Download](https://drive.google.com/file/d/10h8VI8_V61cWSaPaf_CH7XazLfyFArJ0/view?usp=sharing) |
vBulletin | v3.7-3.8 | [Download](https://drive.google.com/file/d/1mltc7RH-O5ILEsIqNZNXKiRxqhNEQslL/view?usp=sharing) |
vBulletin | v4.2 | [Download](https://github.com/Destructor/vBGamEz) | [@Destructor](https://github.com/Destructor)