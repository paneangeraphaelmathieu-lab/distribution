# ⚙️ Configuration du Site - Eunice Distribution

Ce document explique comment personnaliser et configurer le site selon vos besoins.

---

## 📋 Table des Matières

1. [Informations de l'Entreprise](#informations-de-lentreprise)
2. [Couleurs et Charte Graphique](#couleurs-et-charte-graphique)
3. [Produits](#produits)
4. [Galerie Photos](#galerie-photos)
5. [Témoignages](#témoignages)
6. [Fournisseurs](#fournisseurs)
7. [Partenaires et Clients](#partenaires-et-clients)
8. [Formulaires](#formulaires)
9. [Chat Bot](#chat-bot)
10. [Navigation](#navigation)

---

## 1️⃣ Informations de l'Entreprise

### Localisation dans le code

**Fichier**: `index.html`

#### Logo
```html
<!-- Ligne ~17 et ~347 -->
<img src="https://www.genspark.ai/api/files/s/sceg317U" alt="Eunice Distribution Logo">
```

**Pour changer**: Remplacez l'URL par celle de votre logo.

#### Informations Légales
```html
<!-- Section À Propos, lignes ~150-170 -->
<div class="info-item">
    <strong>Capital Social:</strong>
    <p>5 000 000 F CFA</p>
</div>
```

**Pour modifier**: Changez directement dans la section `#apropos`.

#### Contact
```html
<!-- Section Contact, lignes ~320-340 -->
<p>+225 XX XX XX XX XX</p>
<p>contact@eunice-distribution.ci</p>
```

**Pour changer**: Remplacez par vos vraies coordonnées.

---

## 2️⃣ Couleurs et Charte Graphique

### Localisation dans le code

**Fichier**: `css/style.css`

```css
/* Lignes 1-15 */
:root {
    --primary-yellow: #FFD700;    /* Jaune principal */
    --primary-green: #2ECC71;     /* Vert principal */
    --dark-green: #229954;        /* Vert foncé */
    --light-green: #58D68D;       /* Vert clair */
    --white: #FFFFFF;             /* Blanc */
    --black: #1a1a1a;            /* Noir */
    --gray: #666666;             /* Gris */
    --light-gray: #F5F5F5;       /* Gris clair */
}
```

**Pour changer les couleurs**:
1. Ouvrez `css/style.css`
2. Modifiez les valeurs dans `:root`
3. Toutes les couleurs du site seront automatiquement mises à jour

---

## 3️⃣ Produits

### Localisation dans le code

**Fichier**: `js/data.js`

```javascript
/* Lignes 6-92 */
const produitsData = [
    {
        id: 1,
        nom: "Réactifs de Laboratoire Premium",
        categorie: "reactifs", // reactifs, consommables, equipements, medicaux
        description: "Description du produit...",
        image: "https://...",
        icon: "fa-flask"
    },
    // ... autres produits
];
```

### Ajouter un produit

```javascript
{
    id: 13, // Incrémentez l'ID
    nom: "Nom du nouveau produit",
    categorie: "reactifs", // Choisir parmi: reactifs, consommables, equipements, medicaux
    description: "Description détaillée",
    image: "URL_de_l_image",
    icon: "fa-icon-name" // Voir Font Awesome
}
```

### Catégories disponibles
- `reactifs` - Réactifs de laboratoire
- `consommables` - Consommables médicaux
- `equipements` - Équipements de laboratoire
- `medicaux` - Matériels médicaux

---

## 4️⃣ Galerie Photos

### Localisation dans le code

**Fichier**: `js/data.js`

```javascript
/* Lignes 95-140 */
const galerieData = [
    {
        id: 1,
        url: "URL_de_l_image",
        categorie: "laboratoire", // laboratoire, equipement, equipe
        titre: "Titre de l'image"
    }
];
```

### Ajouter une image

```javascript
{
    id: 10, // Incrémentez l'ID
    url: "URL_de_votre_image",
    categorie: "laboratoire", // Choisir parmi: laboratoire, equipement, equipe
    titre: "Titre descriptif de l'image"
}
```

---

## 5️⃣ Témoignages

### Localisation dans le code

**Fichier**: `js/data.js`

```javascript
/* Lignes 143-196 */
const temoignagesData = [
    {
        id: 1,
        nom: "Dr. Nom Prénom",
        poste: "Fonction, Entreprise",
        avatar: "URL_photo",
        texte: "Citation du témoignage...",
        note: 5 // Sur 5
    }
];
```

### Ajouter un témoignage

```javascript
{
    id: 6,
    nom: "Nom complet du client",
    poste: "Fonction et organisation",
    avatar: "URL_de_la_photo",
    texte: "Le témoignage complet du client...",
    note: 5 // Entre 1 et 5
}
```

**Note**: Pour les avatars, vous pouvez:
- Utiliser de vraies photos (avec autorisation)
- Utiliser des initiales avec `<i class="fas fa-user"></i>`

---

## 6️⃣ Fournisseurs

### Localisation dans le code

**Fichier**: `js/data.js`

```javascript
/* Lignes 199-297 */
const fournisseursData = [
    {
        id: 1,
        nom: "Nom du fournisseur",
        pays: "Pays",
        flag: "🇫🇷", // Emoji drapeau
        description: "Description...",
        specialites: ["Spé 1", "Spé 2", "Spé 3"]
    }
];
```

### Emojis drapeaux courants
- 🇫🇷 France
- 🇺🇸 USA
- 🇩🇪 Allemagne
- 🇨🇭 Suisse
- 🇬🇧 Royaume-Uni
- 🇯🇵 Japon
- 🇨🇮 Côte d'Ivoire

---

## 7️⃣ Partenaires et Clients

### Localisation dans le code

**Fichier**: `js/data.js`

#### Partenaires
```javascript
/* Lignes 300-336 */
const partenairesData = [
    {
        id: 1,
        nom: "Nom du partenaire",
        type: "Type d'organisation",
        icon: "fa-hospital" // Icon Font Awesome
    }
];
```

#### Clients
```javascript
/* Lignes 339-437 */
const clientsData = [
    {
        id: 1,
        nom: "Nom du client",
        type: "Type d'établissement",
        icon: "fa-hospital"
    }
];
```

---

## 8️⃣ Formulaires

### Configuration Email

**Pour recevoir les emails des formulaires**, plusieurs options:

#### Option 1: FormSubmit (Gratuit, Simple)

**Fichier**: `index.html`

Modifiez la balise `<form>`:
```html
<!-- Formulaire de Devis, ligne ~246 -->
<form id="devisForm" action="https://formsubmit.co/VOTRE_EMAIL@exemple.com" method="POST">
```

#### Option 2: Formspree (Gratuit + Payant)

1. Créez un compte sur formspree.io
2. Récupérez votre ID de formulaire
3. Modifiez:
```html
<form id="devisForm" action="https://formspree.io/f/VOTRE_ID" method="POST">
```

#### Option 3: Backend Custom

Développez votre propre API pour traiter les formulaires.

---

## 9️⃣ Chat Bot

### Localisation dans le code

**Fichier**: `js/data.js`

```javascript
/* Lignes 440-457 */
const chatResponses = {
    "bonjour": "Réponse...",
    "produits": "Réponse...",
    // Ajoutez vos mots-clés ici
};
```

### Ajouter une réponse

```javascript
"mot-cle": "Réponse automatique du bot",
```

Le bot cherche le mot-clé dans le message de l'utilisateur et répond automatiquement.

---

## 🔟 Navigation

### Localisation dans le code

**Fichier**: `index.html`

```html
<!-- Lignes 27-37 -->
<ul class="nav-menu">
    <li><a href="#accueil">Accueil</a></li>
    <li><a href="#apropos">À Propos</a></li>
    <!-- ... -->
</ul>
```

### Ajouter une section

1. Ajoutez le lien dans le menu:
```html
<li><a href="#nouvelle-section">Nouvelle Section</a></li>
```

2. Créez la section dans le HTML:
```html
<section id="nouvelle-section" class="section">
    <div class="container">
        <h2>Titre de la Section</h2>
        <!-- Contenu -->
    </div>
</section>
```

---

## 🎨 Personnalisation Avancée

### Modifier les Animations

**Fichier**: `css/style.css`

```css
/* Transition globale */
:root {
    --transition: all 0.3s ease; /* Changez la durée */
}
```

### Modifier les Tailles

```css
/* Tailles de police */
.hero-title {
    font-size: 56px; /* Changez la taille */
}

.section-title {
    font-size: 42px;
}
```

### Modifier les Ombres

```css
:root {
    --shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    --shadow-hover: 0 8px 25px rgba(0, 0, 0, 0.15);
}
```

---

## 📊 Analytics

### Google Analytics

**Fichier**: `index.html`

Ajoutez avant `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Remplacez `GA_MEASUREMENT_ID` par votre ID Google Analytics.

---

## 🔧 Maintenance

### Mise à jour des Bibliothèques

Vérifiez régulièrement les versions:

```html
<!-- Font Awesome -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.4.0/css/all.min.css">

<!-- AOS -->
<link href="https://cdn.jsdelivr.net/npm/aos@2.3.4/dist/aos.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/aos@2.3.4/dist/aos.js"></script>
```

---

## 📞 Support

Pour toute question sur la configuration:
1. Consultez ce fichier CONFIG.md
2. Référez-vous à README.md
3. Vérifiez GUIDE_DEPLOIEMENT.md

---

**Dernière mise à jour**: 24 novembre 2024
**Version**: 1.0.0