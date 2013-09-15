Ennek a leírásnak a célja az, hogy mindenki megkapja a szükséges információt ahhoz, hogy a lehető legrövidebb idő alatt be tudjon kapcsolódni a Drupal.hu megújítási munkálataiba.


## Alapkövetelmények
Az itt leírt lépések végrehajtásához szükséges egy GitHub regisztráció és a /drupalhu/drupal.hu repó fork-olása. 

A Drupal alapkövetelményeinek leírása megtalálható a hivatalos [kézikönyvben](https://drupal.org/documentation/install)

Jelen dokumentum nem tér ki a fő komponensek telepítésére és beállítására (Apache/Nginx, MySQL, PHP)
Viszont ad némi irány mutatást az *Apache Solr* telepítéséhez és konfigurációjához, lásd lejjebb.

## Környezet függő értékek
Mindenkinek egyedi a saját, jól megszokott munka környezete. Éppen ezért elképzelhető, hogy az alábbi leírásban javasolt parancsok nem működnek mindenhol.

Jelen dokumentum nem tér ki a különböző operációs rendszerek változataira (WinXp, Win7-8, OS X, *nix).
A különbségeket mindenki kezelje le magának a saját környezetének megfelelően.

A fájlrendszer útvonalakra, domain nevekre és egyebekre az alábbi álnevekkel hivatkozunk a leírás további részében:
<dl>
  <dt>GITHUB_USERNAME</dt>
  <dd>Ez a te GitHub-os felhasználó neved.</dd>

  <dt>GITHUB_USERNAME_LOWER</dt>
  <dd>Ez a te GitHub-os felhasználó neved csupa kisbetűvel.</dd>

  <dt>DOC_ROOT</dt>
  <dd>Az a fájlrendszer útvonal, ami arra a könyvtárra mutat ami a <code>git clone ...</code> parancs futtatása után az <code>index.php</code>-t tartalmazza.<br />
      Például: ~/public_html/vhost/drupalhu-redesign.localhost/docroot</dd>
  
  <dt>HTTP_HOST</dt>
  <dd>Böngészőben ezt az URL-t kell beírni a weboldal megtekintéséhez. "http://" nélkül!<br />
      Például: drupalhu-redesign.localhost</dd>
  
  <dt>DB_NAME</dt>
  <dd>A választott MySQL adatbázis neve.<br />
      Például: drupalhu_redesign</dd>
  
  <dt>SOLR_ROOT</dt>
  <dd>Az Apache Solr letöltése és kicsomagolása után létrejött könyvtár<br />
      Az alábbi könyvtárak és fájlok találhatóak benne. 
  </dd>
  <ul>
    <li>D contrib</li>
    <li>D dist</li>
    <li>D docs</li>
    <li>D example</li>
    <li>D licenses</li>
    <li>F CHANGES.txt</li>
    <li>F LICENSE.txt</li>
    <li>F NOTICE.txt</li>
    <li>F README.txt</li>
    <li>F SYSTEM_REQUIREMENTS.txt</li>
  </ul>
  
  <dt>SOLR_CORE_NAME</dt>
  <dd>A multicore-hoz tartozó <code>solr.xml</code>-ben a <code>core[name]</code> attribútum értéke.<br />
      Például: drupal.hu-redesign</dd>

  <dt>SOLR_CORE_INSTANCE_DIR</dt>
  <dd>A multicore-hoz tartozó <code>solr.xml</code>-ben a <code>core[instanceDir]</code> attribútum értéke.<br />
      Például: drupal.hu-redesign</dd>
</dl> 

## Forráskód beszerzése
1. Jelen pillanatban a DOC_ROOT még nem létezik, ezért be kell lépni az eggyel feljebbi könyvtárba. A példa szerint ez a `~/public_html/vhost/drupalhu-redesign.localhost`<br />
`cd ~/public_html/vhost/drupalhu-redesign.localhost`<br />
1. `git clone --branch redesign git@github.com:drupalhu/drupal.hu.git docroot`<br />
   Ezzel létrejön a `docroot` könyvtár, melyre a továbbiakban DOC_ROOT néven hivatkozunk.<br />
   A távoli repó *origin* néven lett hozzá adva.<br />
   Akár 3 különböző (github/drupalhu, github/saját-fork, acquia) távoli repó is használatban lehet, ezért nem biztos hogy egyértelmű, hogy az *origin* hová is mutat. Megfontolandó a `git clone` parancsban a `--origin gh-drupalhu` kapcsoló használata vagy utólag a `git remote rename origin gh-drupalhu`
1. `cd DOC_ROOT`
1. Adjuk hozzá távoli repóként a saját GitHub-os fork-unkat.<br /> 
   `git remote add gh-GITHUB_USERNAME_LOWER git@github.com:GITHUB_USERNAME/drupal.hu.git`

## HTTP szerver
A HTTP szerver konfigurációjában be kell állítani egy új virtualhost-ot, aminek *DocumentRoot*-ja az előbb kiklónozott kódbázisra mutat (DOC_ROOT). Elméletileg nem szükséges a virtualhost, de alkönyvtárban még senki nem próbálta, és könnyen lehet, hogy lesznek linkek amik nem működnek majd. Tehát javasol a virtualhost.

## Adatbázis mentés
@todo Fogalmam sincs, hogy honnan lehet letölteni a dump-ot, de éppen ezért ide kéne vésni a linkjét.

1. MySQL terminál megnyitása<br />
   `mysql`
1. `CREATE DATABASE DB_NAME;`
1. MySQL terminál bezárása<br />
   `exit`
1. A letöltött DB dump beimportálása<br />
   `mysql DB_NAME < path-to/dump.sql`

## Apache Solr szerver
A keresési funkciók életre keltéséhez szükség van egy Apache Solr szerver telepítésére is.<br />
A legfrissebb [letölthető](http://lucene.apache.org/solr/mirrors-solr-latest-redir.html?) az Apache Solr hivatalos oldaláról.

1. A `solr-X.X.X.zip` kicsomagolása valahová.<br />
   Az `X.X.X` a pontos verziószámot jelenti.<br />
   Ilyenkor létre jön egy `solr-X.X.X` könyvtár, amire a továbbiakban SOLR_ROOT néven hivatkozunk.
1. `cd SOLR_ROOT`
1. `mkdir example/multicore/SOLR_CORE_INSTANCE_DIR`
1. `cp contrib example/contrib`
1. A Solr core konfigurációs fájlok másolása. **Az még kérdéses, hogy honnan**<br />
   A verzió szám változhat. @todo
   `cp DOC_ROOT/sites/all/modules/contrib/search_api_solr/solr-conf/4.x PATH_TO_SOLR/example/multicore/drupal.hu-redesign/conf`
1. Kicsit igazítani kell az `example/multicore/solr.xml` fájl tartalmán.<br />
   Megjegyzések nélkül így nézzen ki (ügyelve a változók behelyettesítésére):
1. 
```XML
<?xml version="1.0" encoding="UTF-8" ?>
<solr persistent="false">
  <cores adminPath="/admin/cores" host="${host:}" hostPort="${jetty.port:8983}" hostContext="${hostContext:solr}">
    <core name="SOLR_CORE_NAME" instanceDir="SOLR_CORE_INSTANCE_DIR" />
  </cores>
</solr>
```
1. Valahogy el kell indítani a Solr szervert.<br />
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
1. Akkor most nézzük meg hogy mit csináltunk<br />
   [http://localhost:8983/solr](http://localhost:8983/solr)

## A Drupal előkészítése
1. `cd DOC_ROOT`
1. Meg kell nézni, hogy a `files` és `files/private` könyvtárak léteznek-e, és hanem akkor létrehozni őket, és a HTTP szerver számára írási jogot adni.
1. A `sites/default/settings.php` létrehozása.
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
   Ha esetleg nem lenne telepítve [Registry Rebuild](https://drupal.org/project/registry_rebuild)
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
1. Search API 
   1. Beállítások `http://HTTP_HOST/admin/config/search/search_api/server/ujsolr/edit`
      1. **Solr path** = /solr/SOLR_CORE_NAME
      1. A **Basic HTTP authentication** fieldset-et ki kell nyitni és megnézni, hogy mi van benne, mert a böngésző hajlamos kitölteni, ami hibás működéshez vezethet.
      1. Beállítások mentése.
   1. Újra indexelés.
      1. http://HTTP_HOST/admin/config/search/search_api/index/tartalom/status
      1. http://HTTP_HOST/admin/config/search/search_api/index/hozzaszolas/status

Ez a leírás még nagyon nincsen kész. Aki hibát vagy hiányosságot talál és van szerkesztési joga, akkor csak bátran :-)
Akinek meg nincsen az küldjön be issue-t.