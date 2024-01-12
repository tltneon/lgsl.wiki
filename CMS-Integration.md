### CMS Integration
CMS Name | CMS Version| Link | Author
-|-|-|-
e107 | v2.3+ | [Download](https://github.com/Jimako-e107-plugins/lgsl) | [@Jimmi08](https://github.com/Jimmi08)
PHPBB | v3.2+ | [Download](https://github.com/impossibleartist/phpBB_LGSL) / [Mirror](https://drive.google.com/file/d/12Wl9OKtGlDMKX4x22hGUVXsAkmisR2yE/view?usp=sharing) | [@impossibleartist](https://github.com/impossibleartist)

## Install with Composer
```
composer require tltneon/lgsl 7.0.0
```
Querying:
```php
<?php
  include("vendor/autoload.php");
  $server = new tltneon\LGSL\Server([
	'type' => 'urbanterror',
	'ip' => '85.27.184.76',
	'c_port' => 27961,
	'q_port' => 27961,
  ]);
  $server->lgsl_live_query();
?>
```
Printing:
```php
<p>Name: <?= $server->get_name(); ?></p>
<p>Players: <?= $server->get_players_count(); ?></p>
<p>Map: <?= $server->get_map(); ?></p>
<p>IP: <?= $server->get_ip(); ?>:<?= $server->get_c_port(); ?></p>
<p><a href="<?= $server->get_software_link(); ?>">Connect!</a></p>
```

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