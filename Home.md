E-Gare - Wiki GitHub

Présentation du Projet

E-Gare est une plateforme innovante dédiée à la modernisation du transport routier à Madagascar. Son objectif est de simplifier la réservation de taxi-brousse et d'améliorer l'expérience des voyageurs grâce à une solution numérique intuitive et efficace. L'application permet aux usagers de rechercher, réserver et payer leurs trajets en toute simplicité.

Vision

Notre vision pour E-Gare est d'encourager un voyage éco-responsable et durable tout en assurant une satisfaction client optimale. Nous nous engageons à :

Réduire l'empreinte carbone du transport routier.

Offrir un service à la clientèle de haute qualité et accessible.

Sensibiliser les usagers aux pratiques de voyage durables.

Fonctionnalités

E-Gare propose plusieurs fonctionnalités essentielles pour améliorer l'expérience utilisateur :

Réservation de Trajets : Sélectionnez votre destination, choisissez votre taxi-brousse et réservez votre place en quelques clics.

Suivi en Temps Réel : Suivez l’emplacement de votre taxi-brousse en direct et recevez des notifications sur votre trajet.

Options de Paiement Sécurisées : Bénéficiez de diverses solutions de paiement sécurisées pour une réservation sans tracas.

Support Client : Un service client disponible 7j/7 pour répondre à vos préoccupations.

Évaluation des Conducteurs : Notez votre conducteur après chaque trajet pour garantir un service de qualité et la sécurité des passagers.

Sensibilisation Écologique : Recevez des conseils sur des pratiques de voyage éco-responsables.

Technologies Utilisées

E-Gare est basé sur une stack technologique moderne comprenant :

Frontend : React.js, HTML5, CSS3

Backend : Node.js, Express

Base de Données : MongoDB

API de Paiement : Stripe, PayPal

Cartographie : Google Maps API

Installation et Configuration

Prérequis

Assurez-vous d'avoir installé les éléments suivants avant de démarrer le projet :

Node.js (v14 ou supérieur)

MongoDB

Un compte Stripe et PayPal pour la gestion des paiements

Une clé API Google Maps

Installation

Clonez le dépôt GitHub :

git clone https://github.com/votre-repo/e-gare.git
cd e-gare

Installez les dépendances :

npm install

Configurez les variables d'environnement :

Créez un fichier .env à la racine du projet et ajoutez les informations suivantes :

DATABASE_URL=mongodb://localhost:27017/e-gare
STRIPE_API_KEY=your_stripe_api_key
PAYPAL_CLIENT_ID=your_paypal_client_id
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

Lancement du Projet

Pour démarrer le serveur backend :

npm run dev

Pour lancer le frontend (dans un autre terminal) :

cd client
npm start

Contribution

Nous encourageons la contribution au projet ! Pour contribuer :

Forkez le dépôt.

Créez une branche pour vos modifications : git checkout -b feature-nom.

Faites vos modifications et commitez-les : git commit -m "Ajout de la fonctionnalité X".

Poussez votre branche : git push origin feature-nom.

Soumettez une Pull Request.

Licence

E-Gare est sous licence MIT. Consultez le fichier LICENSE pour plus d’informations.

Contact

Si vous avez des questions ou des suggestions, n'hésitez pas à nous contacter à support@e-gare.com.
