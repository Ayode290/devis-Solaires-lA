# Devise Solaires IA
Demo en live https://8tfcz7hwg4garzyd2xeyxb.streamlit.app/~/+/#agent-de-maintenance-predictive
Agent IA qui génère un devis photovoltaïque complet en moins de 2 min pour le Bénin. Projet soumis à AI Hackathon.

## 1. Le Problème
Au Bénin, obtenir un devis solaire prend 3 à 7 jours. Il faut un déplacement technicien, des calculs manuels, des devis papier. Résultat : 90% des ménages et PME renoncent au solaire à cause du coût et des délais.

## 2. Solution : Comment fonctionne Devise Solaires IA
`Devise Solaires IA` est un agent multi-étapes. L'utilisateur remplit 1 seul formulaire et l'IA fait tout le reste.

**Étape 1 : Input Utilisateur**
L'utilisateur renseigne : 
1.  Ville au Bénin
2.  Budget FCFA 
3.  Surface toit m²
4.  Consommation kWh/mois
5.  Type de toiture : Tôle, Dalle, Tuile

**Étape 2 : Moteur de Calcul IA**
1.  `Agent Météo` : Récupère l'irradiation solaire GHI de la ville via API.
2.  `Agent Dimensionnement` : Calcule la puissance kWc, le nombre de panneaux, la batterie, l'onduleur, les câbles.
3.  `Agent Prix Bénin` : Applique la base de prix locaux : panneau, structure, installation, transport, TVA.
4.  `Agent Gemini` : Rédige le devis PDF pro + une note vulgarisée pour le client non-technique.

**Étape 3 : Output en 2 min**
L'utilisateur télécharge :
1.  `Devis PDF` : Détail matériel, main d'oeuvre, total TTC, conditions
2.  `ROI` : Temps de retour sur investissement en années
3.  `Économies 25 ans` : Gain total vs facture SBEE
4.  `Schéma` : Plan d'implantation des panneaux sur le toit

## 3. Stack Technique
-   **Frontend** : Streamlit
-   **IA / LLM** : Google Gemini API pour la rédaction
-   **Backend** : Python, Pandas, NumPy pour les calculs
-   **Data Météo** : API OpenWeather / Splunk
-   **Génération PDF** : ReportLab
-   **Déploiement** : Streamlit Community Cloud

-   
