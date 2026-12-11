# Les jeunes sont-ils réellement plus inquiets du changement climatique ?

*Et cette inquiétude se traduit-elle en comportements ? Analyse de l’European Social Survey 2016 (23 pays)*

## 1. Problématique

Depuis la fin des années 2010, les jeunes sont souvent présentés comme la « génération climat ». Les grèves scolaires lancées en 2018, l’omniprésence de l’« éco-anxiété » dans les médias et la place des jeunes militants dans le débat public installent l’idée que les jeunes seraient, par nature, plus préoccupés par le changement climatique que leurs aînés. Cette idée est rarement vérifiée, alors qu’elle a des conséquences concrètes.

**Pourquoi c’est problématique.** Cette représentation pose trois difficultés :

- **Un constat supposé plutôt que mesuré.** Une mobilisation visible peut venir d’une minorité très engagée, sans que toute une classe d’âge soit plus inquiète. Confondre les deux revient à généraliser à partir des cas les plus médiatisés.
- **Un risque de mauvais ciblage des politiques publiques.** Si l’on considère que les jeunes sont « déjà convaincus », on peut négliger de les accompagner, ou à l’inverse faire reposer sur eux seuls la responsabilité de la transition. Savoir quels publics sont inquiets, et sous quelle forme, est utile pour concevoir des mesures acceptées.
- **Un écart possible entre inquiétude et action.** Être inquiet ne veut pas dire agir. La littérature parle d’écart entre attitudes et comportements (*attitude-behaviour gap*). Les jeunes pourraient être inquiets sans changer leurs pratiques, ou agir autrement que leurs aînés : moins par des gestes domestiques, davantage par l’engagement politique.

**Problématique.** Nous posons donc la question suivante : *les jeunes Européens sont-ils réellement plus inquiets du changement climatique que leurs aînés, et cette inquiétude se traduit-elle en comportements ?* Nous la décomposons en trois sous-questions :

1. Les jeunes sont-ils plus inquiets, et perçoivent-ils le phénomène différemment ?
2. Leurs comportements déclarés (gestes énergétiques, engagement politique, soutien aux politiques climatiques) diffèrent-ils de ceux des plus âgés ?
3. Le lien entre inquiétude et comportements est-il aussi fort chez les jeunes que chez les autres ?

## 2. Données et méthode

### 2.1 Source : l’European Social Survey, vague 8 (2016)

Nous utilisons l’**European Social Survey (ESS), vague 8, 2016**. Ce choix se justifie de plusieurs façons :

- **Un module dédié au climat.** La vague 8 est la première de l’ESS à comporter un module complet sur le changement climatique et l’énergie. Elle mesure dans un même questionnaire l’inquiétude, la perception des causes, la responsabilité ressentie, les comportements et le soutien aux politiques. On peut donc relier attitudes et comportements chez les mêmes personnes, ce que ne permettent pas des sources séparées.
- **Une enquête de référence et comparative.** L’ESS est une enquête académique en face-à-face, avec un échantillonnage aléatoire et un questionnaire traduit selon un protocole commun. Les réponses sont donc comparables d’un pays à l’autre, ce qui permet de tester si l’écart entre générations est le même partout.
- **Une taille d’échantillon suffisante.** Avec **44 232 répondants** de 15 à 100 ans dans 23 pays européens (et Israël), dont **8 095 jeunes de 15 à 29 ans**, les estimations sont précises, y compris pour des comportements rares comme la participation à une manifestation.
- **Des données ouvertes et une analyse reproductible.** Les données sont librement accessibles, et toutes les analyses sont reproductibles dans le notebook joint ([analyse_climat_jeunes.ipynb](analyse_climat_jeunes.ipynb)).

### 2.2 Variables utilisées

| **Dimension** | **Variable ESS** | **Question / codage retenu** |
|----|----|----|
| Inquiétude | `wrclmch` | Inquiétude face au changement climatique, de 1 (pas du tout) à 5 (extrêmement) ; « inquiet » = 4 ou 5 |
| Cause perçue | `ccnthum` | Changement climatique dû aux processus naturels ou à l’activité humaine ; « cause humaine » = principalement ou entièrement humaine |
| Responsabilité | `ccrdprs` | Sentiment de responsabilité personnelle, de 0 à 10 ; « responsable » = 7 ou plus |
| Gestes énergétiques | `rdcenr`, `eneffap` | Réduit sa consommation d’énergie (souvent ou plus) ; probabilité d’acheter un appareil économe (8 ou plus sur 10) |
| Engagement politique | `sgnptit`, `pbldmn`, `bctprd` | A signé une pétition, manifesté, boycotté un produit au cours des 12 derniers mois |
| Soutien aux politiques | `inctxff`, `sbsrnen`, `banhhap` | Favorable à la taxation des énergies fossiles, aux subventions aux renouvelables, à l’interdiction des appareils énergivores |
| Contrôles | `agea`, `gndr`, `eduyrs`, `mnactic`, `cntry` | Âge, sexe, années d’études, activité principale (étudiant), pays |

*Tableau 1 – Variables de l’ESS 2016 mobilisées et codage retenu.*

Les réponses « ne peut pas réduire sa consommation » (`rdcenr`) et « ne pense pas que le climat change » (`ccnthum`) sont traitées comme valeurs manquantes.

### 2.3 Définition des jeunes et méthode

Nous définissons les **jeunes comme les 15-29 ans**. C’est la borne utilisée par Eurostat et la plupart des statistiques européennes sur la jeunesse, et elle couvre l’ensemble de la « génération climat » au moment de l’enquête. Pour les graphiques, le reste de la population est découpé en tranches de 15 ans (30-44, 45-59, 60-74, 75 ans et plus).

Nous procédons en trois temps, qui suivent les trois sous-questions : (1) le niveau d’inquiétude et la perception du phénomène, (2) les comportements déclarés, (3) le lien entre inquiétude et comportements. Les pourcentages sont pondérés avec le poids d’analyse de l’ESS (`anweight`), qui corrige à la fois le plan de sondage et la taille des pays. Les écarts sont testés par des régressions linéaires qui contrôlent le sexe, le nombre d’années d’études et le pays (effets fixes), avec des erreurs-types robustes. Les variables binaires sont estimées par des modèles de probabilité linéaires, dont les coefficients se lisent directement en points de pourcentage.

## 3. Analyse des données

### 3.1 Les jeunes ne sont pas plus inquiets… mais plus convaincus

À la question « À quel point êtes-vous inquiet du changement climatique ? », **29 % des 15-29 ans** se disent très ou extrêmement inquiets, contre 29 % des 30-44 ans, 31 % des 45-59 ans et 30 % des 60-74 ans. Seuls les 75 ans et plus se détachent légèrement (27 %). La distribution complète des réponses est quasiment identique entre jeunes et aînés. Le sentiment de **responsabilité personnelle** suit un profil en cloche, et les jeunes ne sont pas au-dessus.

![Figure 1](figures/fig1_perception_age.png)

*Figure 1 – Part des répondants selon l’indicateur et le groupe d’âge (pondéré, ESS 2016).*

Ce qui distingue vraiment les jeunes, c’est la **conviction que le changement climatique est d’origine humaine** : 52 % chez les 15-29 ans contre 38 % chez les 75 ans et plus. Après contrôles, l’écart est de **+10 points** (p \< 0,001), alors que l’écart d’inquiétude n’est que de +0,02 point sur une échelle de 1 à 5 : il est statistiquement significatif (p = 0,04), mais négligeable en pratique.

| **Indicateur** | **Écart jeunes vs 30 ans et +** | **IC 95 %** | **p-value** |
|----|:--:|:--:|:--:|
| Inquiétude (échelle 1-5) | +0,02 | \[0,00 ; 0,05\] | 0,04 |
| Très / extrêmement inquiet | +1,4 pt | \[0,3 ; 2,5\] | 0,01 |
| Responsabilité personnelle (0-10) | −0,02 | \[−0,08 ; 0,04\] | 0,49 |
| Cause principalement humaine | +9,7 pts | \[8,5 ; 10,9\] | \< 0,001 |

*Tableau 2 – Effet « jeune » estimé par régression (contrôles : sexe, éducation, pays).*

La moyenne européenne masque cependant des **contextes nationaux opposés** (figure 2). En Islande, en Suède, en Norvège, en Estonie, en Irlande et au Royaume-Uni, les jeunes sont nettement plus inquiets que leurs aînés. En Lituanie, en Hongrie, en Espagne ou en Tchéquie, c’est l’inverse. La France se situe près de zéro (+0,06).

![Figure 2](figures/fig2_ecart_pays.png)

*Figure 2 – Écart d’inquiétude moyenne entre les 15-29 ans et les 30 ans et plus, par pays.*

### 3.2 Des comportements contrastés : moins de gestes, plus d’engagement

Les jeunes ne sont pas « en avance » sur tous les comportements (figure 3) :

- **Gestes individuels : ils font moins.** 54 % des 15-29 ans disent réduire souvent leur consommation d’énergie, contre 72 % des 30 ans et plus (−18 pts), et ils sont moins enclins à acheter un appareil économe (−19 pts).

- **Engagement politique : ils font plus, ou autant.** Ils manifestent davantage (11 % contre 8 %) et signent autant de pétitions, mais boycottent un peu moins.

- **Politiques publiques : ils préfèrent les incitations aux interdictions.** Ils soutiennent davantage la taxation des énergies fossiles (+6 pts) et les subventions aux renouvelables (+3 pts), mais moins l’interdiction des appareils énergivores (−11 pts).

![Figure 3](figures/fig3_comportements.png)

*Figure 3 – Comportements déclarés et soutien aux politiques, 15-29 ans vs 30 ans et plus (pondéré).*

Une explication possible des faibles gestes individuels est le **cycle de vie** : beaucoup de jeunes ne paient pas leurs factures d’énergie et n’achètent pas d’électroménager. Pourtant, contrôler le statut d’étudiant ne réduit presque pas l’écart (de −14,2 à −13,7 pts pour l’énergie, de −17,1 à −15,0 pts pour les achats). Le cycle de vie n’explique donc qu’une partie de l’écart, même si d’autres facteurs non mesurés ici (logement chez les parents, revenus) jouent probablement.

### 3.3 L’inquiétude se traduit-elle en actes ?

Oui, et à tous les âges. Pour **chacun** des huit comportements étudiés, plus on est inquiet, plus on agit. Chez les jeunes, la part de ceux qui réduisent souvent leur consommation d’énergie passe de 35 % chez les « pas du tout inquiets » à 73 % chez les « extrêmement inquiets ». Le soutien à la taxe sur les énergies fossiles passe de 20 % à 55 %.

![Figure 4](figures/fig4_inquietude_action.png)

*Figure 4 – Part des répondants adoptant le comportement selon le niveau d’inquiétude (1 à 5).*

Une régression avec interaction (inquiétude × jeune) montre que le lien est **même légèrement plus fort chez les jeunes** pour trois comportements (différences significatives à 1 %). Il est équivalent pour les autres.

| **Effet d’un point d’inquiétude en plus** | **30 ans et +** | **15-29 ans** | **Différence (p)** |
|----|:--:|:--:|:--:|
| Réduit souvent sa consommation d’énergie | +7,4 pts | +9,4 pts | +2,1 (0,001) |
| A manifesté (12 mois) | +2,1 pts | +3,2 pts | +1,1 (0,006) |
| Pour taxer les énergies fossiles | +7,6 pts | +9,8 pts | +2,2 (\< 0,001) |
| A signé une pétition (12 mois) | +4,8 pts | +5,8 pts | +1,0 (0,07) |
| Achèterait un appareil efficace | +6,7 pts | +6,4 pts | −0,4 (0,57) |

*Tableau 3 – Modèles de probabilité linéaires (contrôles : sexe, éducation, pays). Lecture : chez les 15-29 ans, un point d’inquiétude en plus est associé à +9,4 points de probabilité de réduire souvent sa consommation d’énergie.*

Les jeunes partent donc d’un niveau de gestes plus bas, mais **leur inquiétude « convertit » au moins aussi bien en actes** que celle des aînés. Les R² restent faibles (5 à 15 %) : l’inquiétude n’est qu’un facteur parmi d’autres (revenu, logement, habitudes, offre disponible).

## 4. Discussion et conclusion

### 4.1 Discussion

**Une « génération climat » qui se distingue par ses convictions plus que par son inquiétude.** Le principal résultat va à l’encontre de l’idée reçue : en 2016, l’inquiétude est partagée par toutes les classes d’âge à un niveau très proche. Ce qui sépare les générations, c’est le rapport au savoir scientifique : les jeunes adhèrent nettement plus au consensus sur l’origine humaine du réchauffement. On peut y voir l’effet d’une scolarisation plus longue et d’une socialisation à une époque où ce consensus était déjà établi. L’écart persiste pourtant après contrôle du nombre d’années d’études, ce qui suggère aussi un effet de génération.

**Des contextes nationaux qui comptent.** L’écart d’inquiétude entre jeunes et aînés n’existe que dans certains pays, surtout en Europe du Nord (Scandinavie, Islande, Royaume-Uni, Irlande, Estonie). Ce sont pour la plupart des pays où le débat climatique était déjà très présent dans l’espace public et à l’école. Dans d’autres pays (Lituanie, Hongrie, Espagne, Tchéquie), les jeunes sont au contraire moins inquiets que leurs aînés. La « génération climat » est donc au moins en partie un phénomène national, et une moyenne européenne ne suffit pas à la décrire.

**Un engagement qui passe par d’autres canaux.** Les jeunes font moins de gestes domestiques, mais manifestent plus et soutiennent davantage la taxation des énergies fossiles. Deux lectures sont possibles et ne s’excluent pas. La première est matérielle : les jeunes contrôlent rarement leur logement, leurs factures ou leurs achats d’équipement, et ont donc moins de prise sur les gestes mesurés par l’ESS. La seconde est politique : ils situeraient davantage la solution du côté des choix collectifs (fiscalité, mobilisation) que de la responsabilité individuelle. Leur préférence pour les incitations plutôt que pour les interdictions va dans ce sens. Elle invite à ne pas juger l’engagement des jeunes uniquement à partir des éco-gestes.

**Pas d’inquiétude « de façade ».** Le lien entre inquiétude et comportements est aussi fort, voire un peu plus fort, chez les jeunes. Si les jeunes agissent moins sur certains plans, ce n’est donc pas parce que leur inquiétude serait superficielle, mais parce qu’ils partent d’un niveau plus bas, probablement pour des raisons de situation de vie. Ce résultat nuance l’idée d’un écart entre attitudes et comportements propre aux jeunes : l’écart existe à tous les âges, et les R² faibles montrent que d’autres déterminants (revenu, logement, habitudes, offre disponible) pèsent fortement.

**Implications.** Pour les politiques publiques, ces résultats suggèrent de miser sur les leviers que les jeunes soutiennent déjà (fiscalité carbone, renouvelables) et de lever les obstacles matériels aux gestes individuels plutôt que de les présenter comme un manque de motivation.

### 4.2 Limites

(1) Les données datent de 2016, **avant les grèves scolaires pour le climat** de 2018-2019 : la situation a pu évoluer depuis, et il serait intéressant de refaire l’analyse sur la vague 2020 ou plus récente. (2) Une enquête en coupe ne permet pas de séparer l’effet d’âge (cycle de vie) de l’effet de génération. (3) Les comportements sont déclarés, et la manifestation, la pétition ou le boycott ne portent pas forcément sur le climat. (4) Les modèles linéaires restent simples et ne permettent pas de conclure à une causalité.

### 4.3 Conclusion

En 2016, les jeunes Européens **ne sont pas globalement plus inquiets** que leurs aînés. Ils se distinguent en revanche par une plus forte conviction que le changement climatique est d’origine humaine, et l’écart d’inquiétude existe dans certains pays, surtout en Europe du Nord. Côté comportements, ils font **moins de gestes individuels** mais sont **plus engagés politiquement** et plus favorables à la taxation des énergies fossiles. Enfin, **l’inquiétude se traduit bien en comportements**, et un peu plus fortement chez les jeunes : le problème n’est pas une inquiétude « de façade », mais un niveau de départ de gestes plus faible. L’image d’une « génération climat » uniformément plus inquiète est donc trop simple. Il serait plus juste de parler d’une génération plus convaincue, qui agit autrement.
