1. Ha bármilyen észrevételed van, akkor azt, egy issue-ban jelezd, hogy a többiekkel együtt megbeszélve a lehető legjobb megoldási terv szülessen.
1. `cd DOC_ROOT`
1. Az új fejlesztésnek kell egy új branch.
   1. `git checkout redesign`
   1. `git pull gh-drupalhu redesign:redesign`<br />
      Az előbbi parancsban a *gh-drupalhu* annak a *remote*-nak a neve amelyik a `git@github.com:drupalhu/drupal.hu.git` repóra mutat.
   1. `git checkout -b drupal.hu-iNUMBER`<br />
      Az új branch neve bármi lehet, de érdemes olyat választani amiből látszik, hogy melyik feladathoz tartozik.<br />
      Például: drupal.hu-i42
1. Az előbb létrehozott branch-be gyűlhetnek a kommitok.<br />
   Ha még nem készültél el a feladattal, akkor is érdemes időnként fel push-olni a változtatásokat (lásd következő pont), hogy a többiek lássák éppen hol áll a folyamat, így könnyebben tudnak bekapcsolódni a munkába.
1. `git push gh-GITHUB_USERNAME_LOWER drupal.hu-iNUMBER:drupal.hu-iNUMBER`<br />
   @todo --set-upstream
1. A GitHub webes felületén *Pull request* küldése.<br />
   **Figyelni kell arra, hogy saját *branch*-edet melyik drupalhu/drupal.hu *branch*-el akarod összeolvasztani.**<br />
   A drupalhu/drupal.hu alapértelmezett branch-e a *test*, ezért minden *Pull Request*-nél ez az alapértelmezett beállítás, de ez a felületen megváltoztatható. A legtöbb esetben ezt meg is kell változtatni a *redesign*-ra.<br />
   **Figyelni kell arra, hogy *Pull request* küldésénél a leírás mezőben benne legyen az issue hivatkozás.** Mert ilyenkor az eredeti issue oldalán is látszani fog, hogy jött egy *Pull request*<br />
   [Szöveg formátum leírás](/gitlabhq/gitlabhq/issues/527)<br />
   Ha jól értelmezem, akkor **!42**