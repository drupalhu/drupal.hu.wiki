## Alapkövetelmények
A Drupal alapkövetelményeinek leírása megtalálható a hivatalos [kézikönyvben](https://drupal.org/documentation/install)

## Forráskód beszerzése
`git clone --branch redesign git@github.com:drupalhu/drupal.hu.git public_html`<br />
Ezzel létrejön a `public_html` könyvtár, melyre a továbbiakban DOC_ROOT néven hivatkozunk.

## HTTP szerver
A HTTP szerver konfigurációjában be kell állítani egy új virtualhost-ot, aminek *DocumentRoot*-ja az előbb kiklónozott kódbázisra mutat (DOC_ROOT). Elméletileg nem szükséges a virtualhost, de alkönyvtárban még senki nem próbálta, és erős a gyanúm, hogy lesznek linkek amik nem működnek majd. Tehát javasol a virtualhost.

## Adatbázis mentés
Fogalmam sincs, hogy honnan lehet letölteni a dump-ot, de éppen ezért ide kéne vésni a linkjét.

1. MySQL terminál megnyitása<br />
   `mysql`
2. `CREATE DATABASE drupalhu;`
3. MySQL terminál bezárása<br />
   `exit`
4. A letöltött DB dump beimportálása<br />
   `mysql drupalhu < path-to/dump.sql`

## Apache Solr szerver
A keresési funkciók életre keltéséhez szükség van egy Apache Solr szerver telepítésére is.<br />
A legfrissebb [letölthető](http://lucene.apache.org/solr/mirrors-solr-latest-redir.html?) az Apache Solr hivatalos oldaláról.

1. A `solr-X.X.X.zip` kicsomagolása valahová.<br />
   Az `X.X.X` a pontos verziószámot jelenti.<br />
   Ilyenkor létre jön egy `solr-X.X.X` könyvtár, amire a továbbiakban PATH_TO_SOLR néven hivatkozunk.
1. `cd PATH_TO_SOLR`
1. `mkdir example/multicore/drupal.hu-redesign`
1. `cp contrib example/contrib`
1. A Solr core konfigurációs fájlok másolása. **Az még kérdéses, hogy honnan**
   `cp DOC_ROOT/sites/all/modules/contrib/search_api_solr/solr-conf/4.x PATH_TO_SOLR/example/multicore/drupal.hu-redesign/conf`
1. Kicsit igazítani kell az `example/multicore/solr.xml` fájl tartalmán.<br />
   Megjegyzések nélkül így nézzen ki:
1. 
```XML
<?xml version="1.0" encoding="UTF-8" ?>
<solr persistent="false">
  <cores adminPath="/admin/cores" host="${host:}" hostPort="${jetty.port:8983}" hostContext="${hostContext:solr}">
    <core name="drupal.hu-redesign" instanceDir="drupal.hu-redesign" />
  </cores>
</solr>
```
1. `cd ~/bin`
1. `touch apache-solr-4-start`
1. `chmod 0755 apache-solr-4-start`
1. `vim apache-solr-4-start`
1. 
```bash
#!/bin/bash

cd "PATH_TO_SOLR/example"
# exec nohup java -Dsolr.solr.home=multicore -jar start.jar > /dev/null 2> /dev/null &
exec java -Dsolr.solr.home=multicore -jar start.jar
```
1. `cd`
1. `apache-solr-4-start`

## Title
1. `cd DOC_ROOT`
1. Meg kell nézni, hogy a `files` és `files/private` könyvtárak léteznek-e, és hanem akkor létrehozni őket, és a HTTP szerver számára írási jogot adni.
1. A `sites/default/settings.php` létrehozása.
1. Az adatbázis kapcsolat beállítása. 
1. `cd DOC_ROOT/sites/default`
1. `drush rr`
1. `drush cc all`
1. `drush user-password admin --password=1234`
1. `drush updatedb`
1. `drush pm-enable stage_file_proxy`

## Fejlesztői beállítások a settings.php-ben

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
$conf['drupalhu_search_server_main_path'] = '/solr/drupal.hu-redesign';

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

Ez a leírás még nagyon nincsen kész. Aki hibát vagy hiányosságot talál és van szerkesztési joga, akkor csak bátran :-)
Akinek meg nincsen az küldjön be issue-t.