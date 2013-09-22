1. Ha bármilyen észrevételed van, akkor azt, [egy issue-ban jelezd,](https://github.com/drupalhu/drupal.hu/issues/new) hogy a többiekkel együtt megbeszélve a lehető legjobb megoldási terv szülessen. Mindenki [a saját forkjába dolgozik,](https://github.com/drupalhu/drupal.hu/wiki/Fork) oda push -ol aztán pull request -et kér. Figyelj arra, hogy a saját forkod minél inkább [szinkronban legyen az eredeti repoval.](https://help.github.com/articles/syncing-a-fork)  
1. `cd DOC_ROOT`
1. Az új fejlesztésnek kell egy új branch.
   Az új branch-et mindig abból a branch-ből indítsad, amelyikbe az új fejlesztést szánod.
   1. `git checkout redesign`
   1. `git pull upstream redesign`
   1. `git checkout -b drupal.hu-iNUMBER`<br />
      Az új branch neve bármi lehet, de érdemes olyat választani amiből látszik, hogy melyik feladathoz tartozik.<br />
      Például: drupal.hu-i42 - amiből látható, hogy adott brach a 42. számú issue megoldását célozza.
1. Az előbb létrehozott branch-be gyűlhetnek a kommitok.<br />
   Ha még nem készültél el a feladattal, akkor is érdemes időnként fel push-olni a változtatásokat (lásd következő pont), hogy a többiek lássák éppen hol áll a folyamat, így könnyebben tudnak bekapcsolódni a munkába.
1. `git push origin drupal.hu-iNUMBER:drupal.hu-iNUMBER`<br />
   @todo --set-upstream
1. A GitHub webes felületén *Pull request* küldése.<br />
   **Figyelni kell arra, hogy saját *branch*-edet melyik drupalhu/drupal.hu *branch*-el akarod összeolvasztani.**<br />
   A drupalhu/drupal.hu alapértelmezett branch-e a *test*, ezért minden *Pull Request*-nél ez az alapértelmezett beállítás, de ez a felületen megváltoztatható. A legtöbb esetben ezt meg is kell változtatni a *redesign*-ra.<br />
   **Figyelni kell arra, hogy *Pull request* küldésénél a leírás mezőben benne legyen az issue hivatkozás.** Mert ilyenkor az eredeti issue oldalán is látszani fog, hogy jött egy *Pull request*<br />
   [Szöveg formátum leírás](/gitlabhq/gitlabhq/issues/527)<br />
   Ha jól értelmezem, akkor **#42**