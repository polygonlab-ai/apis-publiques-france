# Journal des changements

Toutes les évolutions notables de ce dépôt sont décrites ici : après la première publication, chaque changement
du catalogue (entrée, sortie, changement de fiche, de type d'accès ou de résultat de test) donne une version de
correctif, publiée automatiquement.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet respecte
le [versionnage sémantique](https://semver.org/lang/fr/).

## [0.1.7] - 2026-12-30 - Catalogue du 30/12/2026 : 3 entrées, 1 sortie, 6 tests changés, 13 autres modifications

### Entrées

- API ouverte de BenchGecko · prix, modèles et entreprises de l'IA : BenchGecko, accès ouvert, test introuvable
- Prix immobiliers par commune - serveur MCP CombienVautMonLogement.fr : CombienVautMonLogement.fr, accès ouvert, test erreur_client
- TempoGéo — API Les pôles d'attraction touristique en Europe : TempoGéo, accès ouvert, test repond

### Sorties

- Outil du Foncier Agricole (service WMS) : absente du catalogue

### Changements de résultat de test

- API Camino : erreur_serveur -> introuvable
- API d'écriture de la base nationale de la règlementation de circulation : repond -> injoignable
- API de Candhis - observatoire côtier national de mesure in situ des états de mer - France métropole et outre-mer : acces_refuse -> injoignable
- Données Temps réel : injoignable -> repond
- Insee : erreur_serveur -> injoignable
- Template : repond -> introuvable

### Autres modifications

- API Gallica Document : documentation_machine_test
- API Gallica IIIF : documentation_machine_test
- API Gallica Recherche : documentation_machine_test
- API Recherche d’Entreprises : description
- Serveur MCP Mitoyens : pesticides par commune : documentation_machine, documentation_machine_test, limites, mots_cles
- Template : documentation_machine_test
- TempoGéo — API Bâti Social France (RPLS) : licence, mots_cles
- TempoGéo — API Bureaux de Vote & Résultats par Bloc Politique : licence, mots_cles
- TempoGéo — API Codes Postaux France : licence, mots_cles
- TempoGéo — API Codes Postaux Italie (CAP) : documentation
- TempoGéo — API Population@ Madagascar 2026 : mots_cles
- TempoGéo — API Sociétés Cotées à Paris : licence, mots_cles
- TempoGéo — API Sociétés Cotées EU / US / UK : licence, mots_cles

### Remarques

- Adresse e-mail retirée (limites) : Serveur MCP Mitoyens : pesticides par commune
- Adresse e-mail retirée (description) : API ouverte de BenchGecko · prix, modèles et entreprises de l'IA

### Listes

- API publiques françaises : 1656
- Hôtes : 305
- Accès ouvert : 1480
- Accès ouvert_avec_compte : 48
- Accès restreint : 128
- Test repond : 1123
- Test acces_refuse : 215
- Test introuvable : 238
- Test erreur_client : 19
- Test erreur_serveur : 5
- Test injoignable : 18
- Test non_teste : 38

## [0.1.6] - 2026-12-23 - Catalogue du 23/12/2026 : 17 entrées, 5 tests changés, 31 autres modifications

### Entrées

- Accessibilité des ERP - Dept 16,17 : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Annuaire santé de la CNAM - Communes EPCI : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- API Cours de l'argent métal : TDMZ Solutions, accès ouvert, test introuvable
- API Cours de l'or en euros : TDMZ Solutions, accès ouvert, test introuvable
- API de données publiques françaises pour agents IA (BODACC, entreprises, adresses) : BOTERNITY, accès ouvert, test repond
- API Données ouvertes OASE — indices territoriaux, PIB, revenus et population : Ayazpoor.fr, accès ouvert, test repond
- API Indicateurs Sociaux Entreprises : Groupement d'Intérêt Public pour la Modernisation des Déclarations Sociales, accès restreint, test non_teste
- API Pitchou - Dérogations espèces protégées : Ministère de la Transition écologique, accès restreint, test acces_refuse
- Bornes de Recharge pour Véhicules Électriques (IRVE) – schéma 2.2.0 - Communes EPCI : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Candidats Présidentielles 2027 : sans organisation, accès ouvert, test repond
- Demandes de valeurs foncières géolocalisées - Communes EPCI : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Liste des établissements du domaine sanitaire et social - Communes EPCI : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Logos et blasons des communes : Agence nationale de la cohésion des territoires, accès ouvert, test repond
- Naissances entre 2014 et 2022 - Communes EPCI : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Résultats des contrôles officiels sanitaires Alim'confiance - Communes EPCI : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- SIRI – PALMBUS Cannes Pays de Lérins : Palmbus, accès ouvert, test erreur_serveur
- Template : sans organisation, accès ouvert, test repond

### Changements de résultat de test

- API Camino : introuvable -> erreur_serveur
- API d'écriture de la base nationale de la règlementation de circulation : injoignable -> repond
- API OpenBase : dirigeants, bilans, procédures collectives, score et site web des entreprises françaises : erreur_client -> repond
- Insee : injoignable -> erreur_serveur
- Service WMS de Géolittoral, portail de la mer et du littoral du Ministère en charge de l'environnement : injoignable -> repond

### Autres modifications

- API Données associations - Ministère de l’Intérieur | Bouquet API Entreprise : description, mots_cles
- API Données fondations - Ministère de l’Intérieur | Bouquet API Entreprise : description
- API Effectifs annuels d'une unité légale - GIP-MDS | Bouquet API Entreprise : description
- API Effectifs mensuels d'un établissement - GIP-MDS | Bouquet API Entreprise : description
- API Eutyn - transparence parlementaire : documentation, documentation_machine, documentation_machine_test
- API Gallica Document : documentation_machine_test
- API Gallica IIIF : documentation_machine_test
- API Gallica Recherche : documentation_machine_test
- API publique OpenPVMapper : description, licence, mots_cles
- API Quotient familial CAF & MSA - CNAF & MSA | Bouquet API Particulier : documentation
- API Recherche d’Entreprises : description
- API Recherche d'offres d'emploi : titre, description, adresse, documentation_machine, documentation_machine_test, page
- API Statut étudiant - MESRI | Bouquet API Particulier : documentation
- Base Adresse Locale (BAL) - Communes EPCI : titre, description, page
- DPE Logements existants (depuis juillet 2021) : description
- DPE Logements neufs (depuis juillet 2021) : description
- DPE Tertiaire (depuis juillet 2021) : description
- Hub'Eau - Piézométrie : documentation_machine_test
- Lieux de covoiturages - Communes EPCI : titre, page
- Liste des entreprises RGE - V1 : titre, adresse, documentation, documentation_machine, page
- ORE - Consommation annuelle d’électricité et gaz par commune : titre, page
- ORE - Infrastructures de réseau de gaz : titre, page
- ORE - Lignes électriques aériennes Basse Tension (BT) : titre, page
- ORE - Lignes électriques aériennes moyenne tension (HTA) : titre, page
- ORE - Lignes électriques souterraines Basse Tension (BT) : titre, page
- ORE - Lignes électriques souterraines moyenne tension (HTA) : titre, page
- PES : titre, page
- Prix des carburants en temps réel, par station - Communes EPCI : titre, description, page
- Répertoire National des Associations - Communes EPCI : titre, page
- Service web (WFS) d'accés aux données du thème des masses d'eau rapportage 2010 (MasseDEau_vrap2010) : documentation_machine_test
- Service WMS de Géolittoral, portail de la mer et du littoral du Ministère en charge de l'environnement : documentation_machine_test

### Listes

- API publiques françaises : 1654
- Hôtes : 302
- Accès ouvert : 1478
- Accès ouvert_avec_compte : 48
- Accès restreint : 128
- Test repond : 1124
- Test acces_refuse : 216
- Test introuvable : 235
- Test erreur_client : 18
- Test erreur_serveur : 7
- Test injoignable : 16
- Test non_teste : 38

## [0.1.5] - 2026-12-16 - Catalogue du 16/12/2026 : 15 entrées, 1 sortie, 7 tests changés, 11 autres modifications

### Entrées

- API API Diplômes et certifications - DGEFP | Bouquet API Particulier : Direction interministérielle du numérique, accès restreint, test repond
- API ChangedOn : les changements d'un registre public, jour par jour, en JSON : ChangedOn, accès ouvert, test introuvable
- API checkers.fr : entreprises françaises (identité, dirigeants, comptes annuels, BODACC, actes en PDF) : sans organisation, accès ouvert_avec_compte, test repond
- API du patrimoine naturel par commune : ZNIEFF, Natura 2000 et aires protégées : sans organisation, accès ouvert, test introuvable
- API Journal des démarches d'une association - Ministère de l’Intérieur | Bouquet API Entreprise : Direction interministérielle du numérique, accès restreint, test repond
- API Observatoire des ABC : sans organisation, accès ouvert, test introuvable
- API Synthèse des revenus et prestations mensuels issus du Dispositif de Ressources Mensuelles (DRM) - CCMSA | Bouquet API Particulier : Direction interministérielle du numérique, accès restreint, test repond
- API Synthèse des revenus et prestations mensuels issus du Dispositif de Ressources Mensuelles (DRM) - CCMSA | Bouquet API Particulier : Direction interministérielle du numérique, accès restreint, test repond
- Délibérations votées par Saintes Grandes Rives, l'Agglo : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Prix des carburants en temps réel, par station, sur le territoire de Saintes Grandes Rives, l'Agglo : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Rejets radioactifs des centrales nucléaires d'EDF SA : Electricité de France, accès ouvert, test repond
- Répertoire National des Associations sur le territoire de Saintes Grandes Rives, l'Agglo : Saintes Grandes Rives, l'Agglo, accès ouvert, test repond
- Serveur MCP checkers.fr : entreprises françaises pour les assistants IA (Claude, ChatGPT, Cursor) : sans organisation, accès ouvert_avec_compte, test erreur_client
- Serveur MCP Seal Open Data : données publiques françaises croisées par commune, EPCI et département : Ariacom, accès ouvert_avec_compte, test acces_refuse
- TempoGéo — API Codes Postaux Italie (CAP) : TempoGéo, accès ouvert, test repond

### Sorties

- Signalements sur la Plateforme SignalWeb : absente du catalogue

### Changements de résultat de test

- API Cotavista : repond -> introuvable
- API d'écriture de la base nationale de la règlementation de circulation : repond -> injoignable
- API de recherche des marchés publics ouverts en Europe : introuvable -> repond
- API Gels des avoirs : introuvable -> injoignable
- API OpenBase : dirigeants, bilans, procédures collectives, score et site web des entreprises françaises : repond -> erreur_client
- Données Temps réel : repond -> injoignable
- Service WMS de Géolittoral, portail de la mer et du littoral du Ministère en charge de l'environnement : repond -> injoignable

### Autres modifications

- API Actes et bilans - INPI | Bouquet API Entreprise : description
- API Cotavista : adresse
- API de recherche des marchés publics ouverts en Europe : description, documentation_machine, limites
- API Engagement : documentation_machine_test
- API Gels des avoirs : documentation_machine_test
- Budget de Saintes Grande Rives, l'Agglo. : titre, page
- Hub'Eau - Vente et achat de produits phytopharmaceutiques : documentation_machine_test
- Karoto Data : API des prix de la voiture d'occasion (France, Allemagne) : documentation_machine_test
- Repères sur les Pesticides et les Pratiques - API : documentation
- Service web (WFS) d'accés aux données du thème des masses d'eau rapportage 2010 (MasseDEau_vrap2010) : documentation_machine_test
- Service WMS de Géolittoral, portail de la mer et du littoral du Ministère en charge de l'environnement : documentation_machine_test

### Remarques

- Adresse e-mail retirée (limites) : API de recherche des marchés publics ouverts en Europe

### Listes

- API publiques françaises : 1637
- Hôtes : 294
- Accès ouvert : 1463
- Accès ouvert_avec_compte : 48
- Accès restreint : 126
- Test repond : 1109
- Test acces_refuse : 215
- Test introuvable : 234
- Test erreur_client : 19
- Test erreur_serveur : 4
- Test injoignable : 19
- Test non_teste : 37

## [0.1.4] - 2026-12-09 - Catalogue du 09/12/2026 : 350 entrées, 2 sorties, 5 tests changés, 10 autres modifications

### Entrées (350)

- API Cotavista : sans organisation, accès ouvert, test repond
- API de recherche des marchés publics ouverts en Europe : sans organisation, accès ouvert, test introuvable
- API EJP Selectra : Selectra, accès ouvert, test repond
- API Tempo Selectra : Selectra, accès ouvert, test repond
- Arrêtés préfectoraux de protection de Biotope (APB) de Guyane (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Arrêtés préfectoraux de protection de Biotope (APB) de Guyane (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Atlas des savanes de Guyane : localisation, patrimonialité et menaces -2022 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Attributions foncières agricoles (2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Attributions foncières agricoles (2023) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Autorisation d'exploitation minière (AEX) de Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Autorisation d'exploitation minière (AEX) de Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Autorisation d'exploitation minière (AEX) de Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Autorisation d'exploitation minière (AEX) de Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Autorisations d'exploitation de carrières de Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bâti autorisé ayant fait l'objet d'un permis de construire déposé entre 1999 et 2015 (2018) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bâti autorisé ayant fait l'objet d'un permis de construire déposé entre 1999 et 2015 (2018) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bâti autorisé ayant fait l'objet d'un permis de construire déposé entre 1999 et 2019 (2023) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Baka Pasi, Saint-Laurent du Maroni 1987 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Baka Pasi, Saint-Laurent du Maroni 1999 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Baka Pasi, Saint-Laurent du Maroni 2006 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Baka Pasi, Saint-Laurent du Maroni 2011 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Baka Pasi, Saint-Laurent du Maroni 2015 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Baka Pasi, Saint-Laurent du Maroni 2017 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Bibi, Saint-Laurent du Maroni 1987 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Bibi, Saint-Laurent du Maroni 1999 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Bibi, Saint-Laurent du Maroni 2006 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Paul Isnard, Saint-Laurent du Maroni 1999 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Paul Isnard, Saint-Laurent du Maroni 2006 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Paul Isnard, Saint-Laurent du Maroni 2011 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Paul Isnard, Saint-Laurent du Maroni 2015 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bati spontané quartier Paul Isnard, Saint-Laurent du Maroni 2017 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bâtiments du référentiel public PCI Vecteur Guyane (archive du 01/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bâtiments du référentiel public PCI Vecteur Guyane (archive du 07/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bâtiments du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bâtiments du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bornes du référentiel public PCI Vecteur Guyane (archive du 01/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bornes du référentiel public PCI Vecteur Guyane (archive du 07/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Bornes du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Bornes du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Carte des emprises des images satellite Pléiades, SPOT 6/7, Lidar, Prises de vues aériennes et levé topo, Guyane (service WMS) : GéoGuyane, accès ouvert, test repond
- Cartes de bruits stratégiques, CBS, Guyane, 2016 (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Cartes de bruits stratégiques, courbes isophones, Guyane, 2016 (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Cartes de bruits stratégiques, zone de bruit, Guyane, 2016 (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Cartographie bancs de sable et sauts du Maroni - Guyane 2023 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Cartographie SDOM (service WMS) : GéoGuyane, accès ouvert, test repond
- Centres de Protection Maternelle et Infantile (PMI) de Guyane en 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Centres Délocalisés de Prévention et de Soins (CDPS) de Guyane en 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Centres hospitaliers de Guyane en 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Communes du référentiel public PCI Vecteur Guyane (archive du 01/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Communes du référentiel public PCI Vecteur Guyane (archive du 07/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Communes du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Communes du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Communes du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Cours d'eau du référentiel public PCI Vecteur Guyane (archive du 01/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Cours d'eau du référentiel public PCI Vecteur Guyane (archive du 07/2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Cours d'eau du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Cours d'eau du référentiel public PCI Vecteur Guyane (en vigueur) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- couverture forêt de fin 2018 sur l'emprise de la Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Curiosités architecturales et paysagères de la ville de Cayenne (2015) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Curiosités architecturales et paysagères de la ville de Saint-Laurent du Maroni (2018) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- DCE, Objectifs d'état assignés aux masses d'eau côtières - Guyane - Version Etat des lieux 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- DCE, Objectifs d'état assignés aux masses d'eau cours d'eau - Guyane - Version Etat des lieux 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- DCE, Objectifs d'état assignés aux masses d'eau de transition - Guyane - Version Etat des lieux 2019" (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- DCE, Objectifs d'état assignés aux masses d'eau plan d'eau - Guyane - Version Etat des lieux 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Déforestation et orpaillage en Guyane entre 2000 et 2018 (service WMS) : GéoGuyane, accès ouvert, test repond
- Délimitation du Domaine Public Maritime (DPM), Île de Cayenne, avril 2018 (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Dentistes libéraux de Guyane en 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Dents creuses issues du recensement insalubrité sur le centre-bourg de Saint-Georges de l'Oyapock (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Distribution du Coq-de-roche orange en Guyane (2014) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Documents d'urbanisme en vigueur en Guyane (service WMS) : GéoGuyane, accès ouvert, test repond
- Domaine Forestier Permanent (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Domaine Forestier Permanent (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Emprise des projets soumis à études d’impacts en Guyane de 2011 à 2017 (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Emprises des acquisitions d'images satellite - ONF Guyane (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises des images satellite Pléiades, SPOT 6/7, Lidar, Prises de vues aériennes et levé topo, Guyane (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises des images satellites acquises (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises des images satellites acquises (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises des images satellites PLEIADE et SPOT commandées par la DEAL Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Emprises des images satellites PLEIADE et SPOT commandées par la DEAL Guyane (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Emprises des images satellites PLEIADE et SPOT commandées par la DGTM Guyane (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises des levés topographique Acquis (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises des prises de vue aérienne acquises (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises Lidar acquis (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises Lidar acquis (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises Lidar en cours (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Emprises Lidar projet (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Ensemble du territoire de Guyane situé en dehors d'une zone agricole (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Etablissements médico sociaux de Guyane en 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Forêts aménagées de l'ONF (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Frontière entre Guyane française – Suriname (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Hydro-ecoregions de la Guyane, (2005) (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Inventaire de la macrofaune benthique (2011), benthos (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Inventaire de la macrofaune benthique (2011), cétacés (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Inventaire de la macrofaune benthique (2011), oiseaux (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Inventaire de la macrofaune benthique (2011), stations (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Inventaire des levés topographiques de la DEAL Guyane, emprises (service WFS) : GéoGuyane, accès ouvert, test introuvable
- Itinéaires de randonnées terrestres et nautiques de Guyane (2019) (service WFS) : GéoGuyane, accès ouvert, test introuvable
- L'Entre-deux Cours : sans organisation, accès ouvert, test non_teste
- Laboratoires de Guyane en 2019 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- Les accidents corporels de la route en Guyane,2018 (service WFS) : GéoGuyane, accès ouvert, test acces_refuse
- … et 250 autres : voir data/historique.csv

### Sorties

- API Diffusion Données Locales : absente du catalogue
- Réseaux - Point de couverture wifi - Grand Poitiers Données métiers : absente du catalogue

### Changements de résultat de test

- API PasDeVélib : erreur_client -> injoignable
- Catalogue Apprentissage : erreur_serveur -> repond
- Explore API v2 https://anglet-opendatapaysbasque.opendatasoft.com : repond -> introuvable
- Insee : repond -> injoignable
- Mobilit API : injoignable -> repond

### Autres modifications

- Accidents de vélo : description
- Acteurs de l'économie circulaire - Que faire de mes objets et déchets : titre
- Catalogue Apprentissage : documentation_machine_test
- Explore API v2 https://anglet-opendatapaysbasque.opendatasoft.com : documentation_machine_test
- Insee : documentation_machine_test
- Itinéraires cyclables secondaires : titre, description, page
- Karoto Data : API des prix de la voiture d'occasion (France, Allemagne) : documentation_machine_test
- Mobilit API : adresse, documentation_machine, documentation_machine_test
- Mobilité - Parcs relais - Grand Poitiers Données métiers : description
- Propreté - Secteurs de collecte - Grand Poitiers Données métiers : description

### Listes

- API publiques françaises : 1623
- Hôtes : 289
- Accès ouvert : 1456
- Accès ouvert_avec_compte : 45
- Accès restreint : 122
- Test repond : 1103
- Test acces_refuse : 214
- Test introuvable : 232
- Test erreur_client : 17
- Test erreur_serveur : 4
- Test injoignable : 16
- Test non_teste : 37

## [0.1.3] - 2026-12-02 - Catalogue du 02/12/2026 : 5 entrées, 5 tests changés, 8 autres modifications

### Entrées

- API Composition du foyer RSA - CNAF & MSA | Bouquet API Particulier : Direction interministérielle du numérique, accès restreint, test repond
- API Composition du foyer RSA - CNAF & MSA | Bouquet API Particulier : Direction interministérielle du numérique, accès restreint, test repond
- API des maisons des lycéens : Good is Merch, accès ouvert, test repond
- API Pousse : indice de pousse des champignons : Pousse, accès ouvert, test introuvable
- API publique PublikConnect : PublikConnect, accès restreint, test repond

### Changements de résultat de test

- API d'écriture de la base nationale de la règlementation de circulation : injoignable -> repond
- API Diffusion Données Locales : repond -> introuvable
- API OpenBase : dirigeants, bilans, procédures collectives, score et site web des entreprises françaises : erreur_client -> repond
- Flux DATEX II des restrictions de circulation : injoignable -> repond
- Mobilit API : repond -> injoignable

### Autres modifications

- API BDNB Expert : documentation_machine_test
- API BDNB Open : documentation_machine_test
- API BDNB Open Plus : documentation_machine_test
- API Données fondations - Ministère de l’Intérieur | Bouquet API Entreprise : mots_cles
- API Extrait RCS - Infogreffe | Bouquet API Entreprise : documentation, mots_cles
- API NATINFo : documentation
- Mobilit API : documentation_machine_test
- Signalements sur la Plateforme SignalWeb : organisation

### Listes

- API publiques françaises : 1275
- Hôtes : 277
- Accès ouvert : 1109
- Accès ouvert_avec_compte : 44
- Accès restreint : 122
- Test repond : 1083
- Test acces_refuse : 52
- Test introuvable : 69
- Test erreur_client : 18
- Test erreur_serveur : 3
- Test injoignable : 15
- Test non_teste : 35

## [0.1.2] - 2026-11-25 - Catalogue du 25/11/2026 : 2 entrées, 1 sortie, 36 tests changés, 10 autres modifications

### Entrées

- Calendrier Tempo à s'abonner (iCalendar) : la couleur de chaque jour dans son agenda : Jour Tempo, accès ouvert, test repond
- Examen civique : API des centres agréés, parcours et coordonnées : reussir-mon-examen-civique.fr, accès ouvert, test introuvable

### Sorties

- Référentiel géographique - Cadastre - Données Hydrographie - Grand Poitiers Données de référence : absente du catalogue

### Changements de résultat de test

- API PasDeVélib : repond -> erreur_client
- BeeMob vehicle-positions GTFS-RT : injoignable -> repond
- BeeMobTrip_Update gtfs rt : injoignable -> repond
- Catalogue Apprentissage : repond -> erreur_serveur
- Concentrations de polluants dans l’air ambiant issues de mesures manuelles en région Centre-Val de Loire (service WFS) : repond -> acces_refuse
- Concentrations moyennes annuelles de polluants dans l’air ambiant issues du réseau permanent de mesures automatiques en région Centre-Val de Loire (service WFS) : repond -> acces_refuse
- Concentrations moyennes horaires de polluants dans l’air ambiant issues du réseau permanent de mesures automatiques en région Centre-Val de Loire (service WFS) : repond -> acces_refuse
- Concentrations moyennes journalières de polluants dans l’air ambiant issues du réseau permanent de mesures automatiques en région Centre-Val de Loire (service WFS) : repond -> acces_refuse
- Concentrations moyennes mensuelles de polluants dans l’air ambiant issues du réseau permanent de mesures automatiques en région Centre-Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les départements de la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les départements de la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les EPCI de la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les EPCI de la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les EPCI de la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les EPCI de la région Centre -Val de Loire (service WFS) : repond -> acces_refuse
- Épisode de pollution pour la région Centre-Val de Loire de la veille jusqu’au lendemain (service WFS) : repond -> acces_refuse
- Episodes de pollution pour la région Centre-Val de Loire pour l'année dernière et jusqu'à la veille (service WFS) : repond -> acces_refuse
- Indice de qualité de l’air des agglomérations pour un an glissant et jusqu’au lendemain (service WFS) : repond -> acces_refuse
- Indice de qualité de l’air des agglomérations sur 3 jours (service WFS) : repond -> acces_refuse
- Indice Pollen des agglomérations pour un an glissant et jusqu’au lendemain (service WFS) : repond -> acces_refuse
- Indice pollinique des agglomérations pour un an glissant et jusqu’au lendemain (service WFS) : repond -> acces_refuse
- Insee : erreur_serveur -> repond
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur la région Centre - Val de Loire pour l’année 2018 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur la région Centre - Val de Loire pour l’année 2020 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur la région Centre - Val de Loire pour l’année 2021 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur la région Centre - Val de Loire pour l’année 2022 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur la région Centre - Val de Loire pour l’année 2022 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur la région Centre - Val de Loire pour l’année 2023 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur les ZAS de la région Centre - Val de Loire pour l’année 2018 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur les ZAS de la région Centre - Val de Loire pour l’année 2020 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur les ZAS de la région Centre - Val de Loire pour l’année 2021 (service WFS) : repond -> acces_refuse
- Populations et territoires exposés au dépassement de la valeur limite de PM10 et du NO2 sur les ZAS de la région Centre - Val de Loire pour l’année 2023 (service WFS) : repond -> acces_refuse

### Autres modifications

- API BDNB Open : documentation_machine_test
- API BDNB Open Plus : documentation_machine_test
- API OpenBase : dirigeants, bilans, procédures collectives, score et site web des entreprises françaises : limites
- API PasDeVélib : documentation_machine_test
- API Tempo Jour Tempo : description
- Catalogue Apprentissage : documentation_machine_test
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans la région Centre -Val de Loire (service WFS) : documentation_machine_test
- Emissions de polluants atmosphériques tous secteurs d’activité confondus dans les EPCI de la région Centre -Val de Loire (service WFS) : documentation_machine_test
- Explore API v2 https://zabal-agriculture.opendata-paysbasque.fr : documentation_machine_test
- Insee : documentation_machine_test

### Remarques

- Adresse e-mail retirée (description) : API Tempo Jour Tempo

### Listes

- API publiques françaises : 1270
- Hôtes : 274
- Accès ouvert : 1107
- Accès ouvert_avec_compte : 44
- Accès restreint : 119
- Test repond : 1078
- Test acces_refuse : 52
- Test introuvable : 67
- Test erreur_client : 19
- Test erreur_serveur : 3
- Test injoignable : 16
- Test non_teste : 35

## [0.1.1] - 2026-11-18 - Catalogue du 18/11/2026 : 9 entrées, 4 tests changés, 1 autre modification

### Entrées

- Acteurs de l'économie sociale et solidaire dédiés au réemploi en Bretagne : Observatoire de l'environnement en Bretagne, accès ouvert, test repond
- API OpenBase : dirigeants, bilans, procédures collectives, score et site web des entreprises françaises : OpenBase, accès ouvert, test erreur_client
- Karoto Data : API des prix de la voiture d'occasion (France, Allemagne) : Karoto, accès ouvert_avec_compte, test repond
- Sentinelle catnat : arrêtés de catastrophe naturelle par commune et délai de déclaration du sinistre : Amacunia, accès ouvert, test introuvable
- Sentinelle créances : procédures collectives du BODACC et date limite de déclaration de créance : Amacunia, accès ouvert, test introuvable
- Sentinelle oppositions : ventes de fonds et fusions du BODACC, avec la date limite d'opposition des créanciers : Amacunia, accès ouvert, test introuvable
- Sentinelle phyto : produits phytosanitaires retirés et délais de vente et d'utilisation : Amacunia, accès ouvert, test introuvable
- Sentinelle syndic : syndic d'une copropriété et fin de son mandat : Amacunia, accès ouvert, test introuvable
- Serveur MCP OpenBase : entreprises françaises pour les assistants IA : OpenBase, accès ouvert, test repond

### Changements de résultat de test

- API d'écriture de la base nationale de la règlementation de circulation : repond -> injoignable
- API de données immobilières (Pillr Data) : annonces de vente analysées, pré-marché, prix immobiliers, loyers et adresses : introuvable -> repond
- API données ouvertes de l'ONISEP : acces_refuse -> repond
- Flux DATEX II des restrictions de circulation : repond -> injoignable

### Autres modifications

- API Open Products Facts : documentation_machine_test

### Listes

- API publiques françaises : 1269
- Hôtes : 272
- Accès ouvert : 1106
- Accès ouvert_avec_compte : 44
- Accès restreint : 119
- Test repond : 1108
- Test acces_refuse : 21
- Test introuvable : 66
- Test erreur_client : 18
- Test erreur_serveur : 3
- Test injoignable : 18
- Test non_teste : 35

## [0.1.0] - 2026-11-14 - Première publication du catalogue

### Ajouté

- `data/apis.json` et `data/apis.csv` : toutes les API publiques du catalogue de data.gouv.fr, avec pour chacune sa fiche (titre, description courte, organisation, type d'accès, adresse, hôte, format, licence, documentation, demande d'accès, disponibilité déclarée, limites, mots-clés, page, dates) et le résultat du test de son adresse.
- Test hebdomadaire de chaque adresse : une requête `GET` sans identifiant, sept résultats possibles (`repond`, `acces_refuse`, `introuvable`, `erreur_client`, `erreur_serveur`, `injoignable`, `non_teste`), code HTTP et date du test.
- Test de la documentation lisible par une machine : `openapi`, `autre`, `injoignable` ou `absente`.
- Disponibilité observée : part des derniers passages (8 au plus, à partir de 3) où l'adresse a répondu ; `data/passages.csv` en garde le détail.
- `data/hotes.json` et `data/hotes.csv` : la lecture par hôte (nombre d'API, organisations, résultat du test, API qui répondent).
- `data/historique.csv` : entrées, sorties, changements de résultat de test et de type d'accès, API écartées.
- `data/source.json` : adresse lue, date de collecte, pages et entrées lues, adresses testées, durée du test, empreinte SHA-256 des données normalisées.
- `schema/apis.schema.json` et `schema/hotes.schema.json` : schémas JSON des deux fichiers principaux.
- `LISTE.md` : les API par organisation, page entièrement générée ; chiffres du catalogue générés dans le README.
- `tools/actualiser.php` : outil sans bibliothèque extérieure qui lit le catalogue, teste les adresses et réécrit les données ; collecte enregistrable et rejouable sans réseau.
- Politesse du test : une requête par seconde au plus par hôte, hôtes à tour de rôle, un second essai seulement après une erreur réseau, hôte en panne laissé tranquille.
- Sécurité du test : protocoles http et https seulement, aucune adresse IP ni adresse locale ou privée appelée, vérification refaite à chaque redirection.
- Aucune adresse e-mail ni point de contact publié ; API écartées automatiquement si une valeur contient une adresse IPv4, un motif de clé d'API ou un mot interdit.
- Garde-fous : rien n'est écrit devant une liste vide, une entrée sans champ obligatoire, plus de 20 % d'API disparues, plus de 30 % d'adresses injoignables ou plus de 25 % de résultats de test changés.

[0.1.7]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.7
[0.1.6]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.6
[0.1.5]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.5
[0.1.4]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.4
[0.1.3]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.3
[0.1.2]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.2
[0.1.1]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.1
[0.1.0]: https://github.com/polygonlab-ai/apis-publiques-france/releases/tag/v0.1.0

---
— Conçu et développé par PolygonLab · polygonlab.ai · Licence MIT
