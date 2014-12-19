**Ez a leírás egy wiki oldal. Aki hibát vagy hiányosságot talál és van szerkesztési joga, akkor csak bátran :-)**  
[Akinek meg nincsen az küldjön be issue-t.](https://github.com/drupalhu/drupal.hu/issues/new)  
A leírás célja, hogy mindenki megkapja a szükséges információt ahhoz, hogy a lehető legrövidebb idő alatt be tudjon kapcsolódni a Drupal.hu megújítási munkálataiba.


## Alapkövetelmények
Az itt leírt lépések végrehajtásához szükséges egy GitHub regisztráció és a [/drupalhu/drupal.hu repó fork -olása](https://github.com/drupalhu/drupal.hu/wiki/Fork). 

A Drupal alapkövetelményeinek leírása megtalálható a hivatalos [kézikönyvben](https://drupal.org/documentation/install)

Jelen dokumentum nem tér ki a fő komponensek telepítésére és beállítására (Apache/Nginx, MySQL, PHP)
Viszont ad némi irány mutatást az *Apache Solr* telepítéséhez és konfigurációjához, lásd lejjebb.

## Környezet függő értékek
Mindenkinek egyedi a saját, jól megszokott munkakörnyezete. Éppen ezért elképzelhető, hogy az alábbi leírásban javasolt parancsok nem mindenkinél működnek.

Jelen dokumentum nem tér ki a különböző operációs rendszerek változataira (WinXp, Win7-8, OS X, *nix).
A különbségeket mindenki kezelje a saját környezetének megfelelően.

A fájlrendszer útvonalakra, domain nevekre és egyebekre az alábbi álnevekkel hivatkozunk a leírás további részében:
<dl>
  <dt>GITHUB_USERNAME</dt>
  <dd>Ez a te GitHub-os felhasználó neved.</dd>

  <dt>GITHUB_USERNAME_LOWER</dt>
  <dd>Ez a te GitHub-os felhasználó neved csupa kisbetűvel.</dd>

  <dt>DOC_ROOT</dt>
  <dd>Az a fájlrendszer útvonal, ami arra a könyvtárra mutat ami a <code>git clone ...</code> parancs futtatása után az <code>index.php</code>-t tartalmazza.<br />
      Például: ~/public_html/vhost/drupalhu.localhost/docroot</dd>
  
  <dt>HTTP_HOST</dt>
  <dd>Böngészőben ezt az URL-t kell beírni a weboldal megtekintéséhez. "http://" nélkül!<br />
      Például: drupalhu.localhost</dd>
  
  <dt>DB_NAME</dt>
  <dd>A választott MySQL adatbázis neve.<br />
      Például: drupalhu</dd>
</dl>


## HTTP szerver
A HTTP szerver konfigurációjában be kell állítani egy új virtualhost-ot, aminek *DocumentRoot*-ja az előbb kiklónozott kódbázisra mutat (DOC_ROOT). Elméletileg nem szükséges a virtualhost, de alkönyvtárban még senki nem próbálta, és könnyen lehet, hogy lesznek linkek amik nem működnek majd. Tehát javasol a virtualhost.

## Adatbázis mentés
**Ez a rész jelenleg nem működik. Bocsi... A migrálás után/közben lesz új szanizált adatbázis, amivel majd lehet dolgozni.**
Töltsd le az adatbázist a http://drupal:bodza@dev.drupal.hu/files/db/db.sql.gz linkről és importáld. 

1. MySQL terminál megnyitása<br />
   `mysql`
1. `CREATE DATABASE DB_NAME;`
1. MySQL terminál bezárása<br />
   `exit`
1. A letöltött DB dump beimportálása<br />
   `mysql DB_NAME < path-to/dump.sql`

## Apache Solr szerver
A keresési funkciók életre keltéséhez szükség van egy Apache Solr szerver telepítésére is.  
Részletes leírást a Solr telepítéséről és beállításáról a search_api modul README.txt állományában találsz. (@todo: néhány linkkel azért segítsünk)

## A Drupal előkészítése
1. `cd DOC_ROOT`
1. Meg kell nézni, hogy a `files` és `files/private` könyvtárak léteznek-e, és hanem akkor létrehozni őket, és a HTTP szerver számára írási jogot adni.
1. A `sites/default/settings.local.php` létrehozása.
1. Az adatbázis kapcsolat beállítása.<br />
   Valami ehhez hasonló lesz.
```php
<?php
$databases = array(
  'default' => array(
    'default' => array(
      'driver' => 'mysql',
      'database' => 'DB_NAME',
      'username' => '',
      'password' => '',
      'host' => '127.0.0.1',
      'port' => '3306',
      'prefix' => '',
    ),
  ),
);
?>
```
1. `cd DOC_ROOT/sites/default`
1. `drush rr`<br />
   Ha esetleg nem lenne telepítve [Registry Rebuild,](https://drupal.org/project/registry_rebuild) itt a remek alkalom, hogy megtedd!
1. `drush cc all`
1. `drush user-password admin --password=1234`
1. `drush updatedb`
1. `drush pm-enable stage_file_proxy`

## Fejlesztői beállítások a settings.local.php -ben

```php
<?php
$conf['reroute_email_enable'] = TRUE;
$conf['reroute_email_address'] = 'no-reply@example.com';

$conf['stage_file_proxy_origin'] = 'http://drupal.hu';
$conf['stage_file_proxy_use_imagecache_root'] = TRUE;
$conf['stage_file_proxy_hotlink'] = FALSE;

// Turn off the GoogleAnalytics.
$conf['googleanalytics_account'] = '';

// Admin menu client cache.
$conf['admin_menu_cache_client'] = TRUE;

// View UI configurations.
$conf['views_ui_show_advanced_help_warning'] = 0;
$conf['views_ui_show_listing_filters'] = 1;
$conf['views_ui_show_advanced_column'] = 1;
$conf['views_ui_show_sql_query'] = 1;

$conf['drupalhu_search_server_main_http_user'] = '';
$conf['drupalhu_search_server_main_http_pass'] = '';
$conf['drupalhu_search_server_main_host'] = '127.0.0.1';
$conf['drupalhu_search_server_main_port'] = '8983';
$conf['drupalhu_search_server_main_path'] = '/solr/SOLR_CORE_NAME';

// Enable CSS aggregation.
$conf['preprocess_css'] = 0;

// Enable JS aggregation.
$conf['preprocess_js'] = 0;

// Error level:
// - 0: None.
// - 1: Errors and warnings.
// - 2: All messages.
$conf['error_level'] = 2;
```

## Első bejelentkezés
1. Bejelentkezés `http://HTTP_HOST/user`
1. Rendszer ellenőrzés `http://HTTP_HOST/admin/reports/status`
1. Search API - _csak akkor érdekes, ha a kereséssel kapcsolatos dolgokon dolgoznál_
   1. Beállítások `http://HTTP_HOST/admin/config/search/search_api/server/ujsolr/edit`
      1. **Solr path** = /solr/SOLR_CORE_NAME
      1. A **Basic HTTP authentication** fieldset-et ki kell nyitni és megnézni, hogy mi van benne, mert a böngésző hajlamos kitölteni, ami hibás működéshez vezethet.
      1. Beállítások mentése.
   1. Újra indexelés.
      1. http://HTTP_HOST/admin/config/search/search_api/index/tartalom/status
      1. http://HTTP_HOST/admin/config/search/search_api/index/hozzaszolas/status