---
title: "Thermostat PID et Plancher chauffant : Dompter l'inertie de la dalle."
linkTitle: "Régulation PID plancher"
slug: "lab_silo3_regulation-pid-plancher"
title_tag: "Régulation PID plancher chauffant : Dompter l'inertie"
meta_description: "Analyse technique PID. Calibrage et gestion de l'inertie pour supprimer l'overshoot thermique."
date: "2026-11-30"
signataire: "Frank Vasseur"
silo: 3
mot_cle: "regulation pid thermostat plancher chauffant"
draft: false
---

> **Sécurité** — Cet article est un support de compréhension technique à titre éducatif uniquement. Les valeurs, calculs et schémas présentés ne remplacent pas l'expertise d'un installateur certifié. Toute installation doit être réalisée et validée par un professionnel qualifié RGE. Autonomia Lab décline toute responsabilité en cas d'application directe de ces informations.

Une dalle béton de 20 cm présente un déphasage thermique de 4,6 heures (Brico-Ressources, 2026). Une **regulation par thermostat** standard de type Tout-ou-Rien (On-Off) ignore cette inertie, provoquant un dépassement de consigne (overshoot) systématique de 1 à 2°C. La seule architecture de contrôle apte à dompter un **plancher chauffant** est un algorithme Proportionnel-Intégral-Dérivé (PID), qui lisse la chauffe en anticipant la réaction de la dalle.

## Le thermostat Tout-ou-Rien : 2°C d'oscillation et surconsommation

Un thermostat standard fonctionne sur un principe d'hystérésis. Pour une consigne de 20°C, il déclenche le circulateur à 19,5°C et le coupe à 20,5°C. Cette bande morte évite les démarrages intempestifs.

Sur un radiateur en aluminium à faible inertie, la réaction est quasi-instantanée. Sur un plancher chauffant hydraulique, c'est une défaillance de conception. La masse de la dalle béton continue de libérer son énergie stockée pendant plusieurs heures après la coupure du circulateur. Le pic de température sur la face extérieure de la dalle intervient avec un retard de plusieurs heures, un phénomène de [LIEN INTERNE : Inertie thermique : Pourquoi un mur lourd déphase mieux que la laine.].

Conséquence directe : la température ambiante dépasse la consigne de 1°C à 2°C, créant une surconsommation énergétique et un inconfort. Le système oscille en permanence autour du point de consigne, sans jamais l'atteindre de manière stable.

## L'algorithme PID : 3 actions pour anticiper la température

La régulation PID est un algorithme qui calcule en continu la puissance de chauffe nécessaire, au lieu d'une simple commande binaire On/Off. Elle se base sur l'analyse de l'erreur, soit l'écart entre la température mesurée et la consigne. Sa commande est la somme de trois actions mathématiques.

### Action Proportionnelle (P) : la réaction à l'erreur instantanée

L'action Proportionnelle (P) ajuste la puissance de chauffe en fonction de l'écart instantané à la consigne. Plus l'erreur est grande, plus la puissance envoyée est élevée.

Ce mode seul est insuffisant. Pour maintenir une température stable compensant les déperditions, une erreur résiduelle (offset ou erreur statique) est nécessaire. Le système se stabilise toujours légèrement en dessous de la consigne.

### Action Intégrale (I) : la correction de l'erreur statique

L'action Intégrale (I) analyse l'historique de l'erreur. Elle cumule l'erreur dans le temps et augmente progressivement la puissance de chauffe pour annuler l'offset laissé par l'action proportionnelle seule.

C'est le paramètre critique pour un plancher chauffant. Un temps d'intégration trop court (réglage agressif) face à une dalle lente provoque un phénomène de "pompage" : des oscillations de grande amplitude et de longue période, pires que celles d'un thermostat Tout-ou-Rien.

### Action Dérivée (D) : l'anticipation (inutilisée en CVC résidentiel)

L'action Dérivée (D) analyse la vitesse de variation de l'erreur. Elle tente de prédire le futur de l'écart pour freiner la chauffe à l'approche de la consigne et ainsi limiter le dépassement.

En pratique, cette action est hypersensible au "bruit" des mesures de sondes (un simple courant d'air). Elle est presque systématiquement désactivée ou fortement filtrée dans les applications CVC résidentielles. La régulation est donc, sur le terrain, une régulation PI (Proportionnelle-Intégrale).

## Calibrage sur site : la constante de temps de la dalle impose le réglage

Le calibrage d'un régulateur PI sur un plancher chauffant ne s'improvise pas. Il découle directement des caractéristiques thermiques de la dalle. La méthode empirique la plus directe sur chantier est la méthode de Ziegler-Nichols en boucle ouverte.

Le protocole consiste à appliquer un échelon de puissance (100% de chauffe) sur un système froid et à enregistrer la courbe de montée en température. L'analyse de cette courbe permet d'identifier deux valeurs clés :
1.  **Le temps mort :** Le délai en minutes/heures entre le démarrage et la première variation de température mesurable.
2.  **La constante de temps :** Le temps nécessaire pour atteindre 63,2% de la variation finale de température.

Ces deux valeurs, qui caractérisent l'inertie du système, permettent de calculer les gains P et I optimaux via les abaques de Ziegler-Nichols.

| Type d'émetteur | Constante de temps indicative | Réglage Intégral (Ti) requis |
|-----------------|-------------------------------|--------------------------------|
| Radiateur Acier | ~1 à 2 h (Brico-Ressources, 2026) | Court |
| Plancher Chauffant (dalle béton 20 cm) | 4,6 h (Brico-Ressources, 2026) | Très long |

*Tableau 1. Comparaison des constantes de temps et impact sur le réglage intégral (Ti). Données issues de Brico-Ressources (2026).*

Pour un plancher chauffant, la constante de temps intégrale (Ti) doit être impérativement supérieure à la constante de temps du processus thermique. Un réglage de Ti sur plusieurs heures est un standard pour lisser la courbe de température et éviter toute oscillation.


---

### Expertises Croisées
- **Hydraulique & Eau :** [LIEN INTERNE : Pompe immergée à 50m : Calculer la HMT sans griller le moteur.]
- **Thermique & Habitat :** [LIEN INTERNE : PAC Air-Eau en relève de fioul : Le schéma (Bouteille de mélange).]
- **Infrastructure :** [LIEN INTERNE : Régime de neutre (TT vs TN) : L'impact sur votre onduleur hybride.]

---

### FAQ : Régulation PID et plancher chauffant

**Pourquoi mon plancher chauffant continue de chauffer après l'arrêt du thermostat ?**
C'est le phénomène d'inertie thermique. La dalle béton a stocké une grande quantité d'énergie et continue de la restituer pendant plusieurs heures. Un thermostat classique ne peut pas gérer ce décalage, d'où un dépassement de la température de consigne.

**Un thermostat PID est-il vraiment nécessaire pour un plancher chauffant ?**
Oui. C'est la seule technologie de régulation capable d'anticiper l'inertie de la dalle. En modulant la puissance de chauffe bien avant d'atteindre la consigne, il évite l'overshoot, garantit le confort et réduit la consommation énergétique.

**Peut-on utiliser un thermostat connecté type Nest ou Netatmo sur un plancher chauffant ?**
Oui, à condition que le thermostat dispose d'un algorithme spécifique pour les systèmes à forte inertie. Les modèles récents intègrent des logiques de type PID (souvent sous un nom marketing) qui "apprennent" la réaction du bâtiment pour lisser la chauffe. Vérifier la compatibilité est impératif.

---

*Frank Vasseur — Expert Systèmes Énergétiques & Thermiques, Autonomia Lab*

> Les données présentées résultent d'une analyse de sources officielles, de normes techniques et d'études indépendantes à la date indiquée. Elles peuvent évoluer.