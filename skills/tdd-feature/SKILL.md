---
name: tdd-feature
description: Force l'écriture de toute nouvelle fonctionnalité en TDD strict (red → green → refactor). À utiliser dès que l'on ajoute, implémente ou développe une fonctionnalité, un use case, une règle métier ou un endpoint, quel que soit le langage. Aucun code de production n'est écrit avant un test qui échoue.
---

# Nouvelle fonctionnalité en TDD

Toute nouvelle fonctionnalité s'écrit en **Test-Driven Development** : le test d'abord, le code ensuite. Pas d'exception sans accord explicite de l'utilisateur.

## Règle d'or

**Aucune ligne de code de production sans un test rouge qui l'exige.**

Si du code de production a été écrit avant le test, le supprimer et recommencer par le test.

## Cycle : Red → Green → Refactor

Répéter par petits incréments (un comportement à la fois) :

1. **Red** : écrire UN test qui décrit le prochain comportement attendu. Le lancer et **constater qu'il échoue**, pour la bonne raison (assertion qui échoue, pas erreur de compilation ou d'import non voulue). Un test qui passe du premier coup ne prouve rien.
2. **Green** : écrire le code **le plus simple** qui fait passer ce test (quitte à retourner une constante). Lancer tous les tests : tout est vert.
3. **Refactor** : nettoyer le code de production **et** de test (duplication, nommage, structure) sans changer le comportement. Relancer les tests : toujours verts.
4. Recommencer avec le comportement suivant.

## Déroulé d'une fonctionnalité

1. **Clarifier** : reformuler la fonctionnalité en une liste courte de comportements/scénarios (cas nominal, cas limites, erreurs). Si c'est ambigu, poser la question avant de coder.
2. **Ordonner** les scénarios du plus simple au plus complexe ; commencer par le cas nominal le plus trivial.
3. **Boucler** Red → Green → Refactor sur chaque scénario.
4. **Conclure** : lancer toute la suite de tests et le linter/build du projet.

## Règles

1. **Un test à la fois** : ne jamais écrire plusieurs tests rouges en parallèle.
2. **Prouver le rouge** : exécuter réellement les tests après chaque test écrit et vérifier le message d'échec. Ne jamais supposer.
3. **Code minimal** : n'implémenter que ce que le test courant exige, pas de généralisation anticipée (YAGNI).
4. **Refactor uniquement au vert**, jamais pendant qu'un test échoue.
5. **Tester le comportement**, pas l'implémentation : pas de test couplé aux détails internes ni aux appels de méthodes privées.
6. **Mocks aux frontières seulement** (I/O, réseau, base, horloge) ; privilégier de vrais objets pour le reste.
7. **Bug = test d'abord** : pour un correctif, écrire d'abord un test qui reproduit le bug (rouge), puis le corriger.
8. Ne pas modifier un test pour le faire passer ; si le test est faux, le corriger explicitement et le dire.
9. Si un skill de nommage de tests est disponible (ex. `given-when-then-tests`), l'appliquer aux tests écrits.

## Rapport d'avancement

À chaque incrément, indiquer brièvement à l'utilisateur :

```
🔴 Red    : <nom du test> — échoue : <raison>
🟢 Green  : <changement minimal> — N tests passent
🔵 Refactor : <ce qui a été nettoyé> (ou « rien à nettoyer »)
```

## Exemple (Kotlin)

Fonctionnalité : appliquer un coupon de réduction à une commande.

```kotlin
// 🔴 1. Test d'abord — échoue : Order.apply n'existe pas / total inchangé
@Test
fun `given valid 10 percent coupon, when applying to order, then total is reduced by 10 percent`() {
    // given
    val order = anOrder(total = 100)

    // when
    order.apply(aCoupon(percent = 10))

    // then
    assertThat(order.total).isEqualTo(90)
}

// 🟢 2. Code minimal pour passer
fun apply(coupon: Coupon) { total = total - total * coupon.percent / 100 }

// 🔵 3. Refactor (extraire le calcul dans Coupon.discountOn(total)), tests toujours verts

// 🔴 4. Scénario suivant : coupon expiré → total inchangé ... et on boucle
```

## Anti-patterns à refuser

| Anti-pattern | Correction |
|---|---|
| Écrire la fonctionnalité puis « ajouter les tests après » | Supprimer le code, repartir du test rouge |
| Écrire 10 tests d'un coup puis tout implémenter | Un test, un incrément |
| Test qui n'a jamais été vu en échec | Le faire échouer d'abord |
| Implémentation complète dès le premier test | Retourner le strict minimum, laisser les tests suivants forcer la généralisation |
| Refactor avec des tests rouges | Revenir au vert d'abord |
