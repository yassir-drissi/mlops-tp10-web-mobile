# TP10 - Bilan
Parcours mobile : React Native (Expo)        Appareil : navigateur du poste (Expo web, port 8081)

## Contrat (etape 3)
| Champ envoye | Type | Bornes |   | Champ renvoye | Type |
|---|---|---|---|---|---|
| montant | number | >0 <=1e+06 |   | fraude | boolean |
| anciennete | integer | >=0 <=600 |   | probabilite | number |
| freq_24h | integer | >=0 <=500 |   | version_modele | string |
| nuit | integer | >=0 <=1 |   | id_requete | string |
Codes : 200 succes, 401 cle absente ou invalide, 422 donnees refusees, 429 trop de requetes

## Flask et Django (etapes 4 a 9)
| Test | Flask v1 | Flask v2 | Django |
|---|---|---|---|
| Mme Benali | Fraude probable : probabilite 0.8899 | Fraude probable : probabilite 0.8899 | Fraude probable : probabilite 0,8899 - modele 1.0.0, referen |
| montant = -5 | Transaction normale : probabilite 0.0011 | Valeur hors bornes : montant |  |
| API arretee | (sans objet) | (sans objet) | Service de prediction indisponible, reessayez plus tard. |

## Plan de tests (etape 17)
| # | Test | Message attendu | Obtenu | Capture |
|---|---|---|---|---|
| 1 | Mme Benali | verdict, 0.8899, version, reference | Fraude probable / Probabilite : 0.8899 / modele 1.0.0 - ref. 9bf5a4d2 | D_trace_mobile.png |
| 2 | montant = -5 | Donnees saisies invalides. | Donnees saisies invalides. | D_t2_moins5.png |
| 3 | mauvaise cle | Application non autorisee. | Application non autorisee. | D_t3_mauvaise_cle.png |
| 4 | conteneur arrete | Pas de connexion / Service indisponible | Pas de connexion au service. / Service de prediction indisponible, reessayez | D_t4_*.png |
| 5 | API muette | Le service ne repond pas, reessayez. | Controle de fraude / Montant (MAD) / Anciennete du compte (mois) / Ope | D_t5_api_muette.png |
| 6 | sans CORS (web) | Pas de connexion au service. | Pas de connexion au service. | D_t6_sans_cors.png |
| 7 | Django, montant -5 | refuse, aucune ligne dans le journal | Assurez-vous que cette valeur est sup?rieure ou ?gale ? 0.01. | D_t7_django_moins5.png |
| 8 | mode avion (tel.) | Pas de connexion au service. | non realise (pas de telephone) | - |

## Trace (etape 16)
Reference application : 9bf5a4d2   Reference Django : a852d120   Lignes du journal : voir docker logs fraude-tp10 (D2_trace_logs.png)
