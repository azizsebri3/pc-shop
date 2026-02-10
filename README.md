# 🖥️ Projet PC Shop - Boutique en ligne d'ordinateurs

## 📖 Description
Projet académique simple d'une boutique en ligne spécialisée dans la vente d'ordinateurs. Ce projet utilise uniquement **HTML** et **CSS** pour créer une interface moderne et responsive.

## 🎯 Objectifs pédagogiques
- Apprendre les bases du HTML5
- Maîtriser le CSS3 et les techniques de mise en page
- Comprendre le design responsive
- Utiliser les images dans un site web
- Créer une interface utilisateur attractive

## 🛠️ Technologies utilisées
- **HTML5** : Structure du site
- **CSS3** : Mise en forme et design
  - Flexbox
  - Grid Layout
  - Animations et transitions
  - Media queries (responsive)

## 📁 Structure du projet
```
projet-khaled/
│
├── index.html          # Page principale
├── style.css           # Fichier de styles
└── README.md           # Documentation
```

## ✨ Fonctionnalités
- ✅ Header avec navigation
- ✅ Bannière d'accueil attractive
- ✅ Grille de produits avec 6 ordinateurs
- ✅ Cartes produits avec images
- ✅ Badges "Nouveau", "Promo", "Top vente"
- ✅ Section avantages (livraison, garantie, etc.)
- ✅ Formulaire de contact
- ✅ Footer informatif
- ✅ Design responsive (mobile, tablette, desktop)
- ✅ Animations au survol

## 🚀 Comment utiliser le projet

### Méthode 1 : Ouverture directe
1. Ouvrir le fichier `index.html` avec un navigateur web
2. Double-cliquer sur le fichier

### Méthode 2 : Avec un éditeur de code
1. Ouvrir le dossier dans VS Code ou un autre éditeur
2. Utiliser l'extension "Live Server" pour un aperçu en direct
3. Clic droit sur `index.html` → "Open with Live Server"

## 🎨 Personnalisation

### Modifier les couleurs
Dans le fichier `style.css`, recherchez :
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```
Changez les codes couleurs (#667eea et #764ba2) selon vos préférences.

### Modifier les images
Les images proviennent d'Unsplash. Pour les remplacer :
1. Trouvez de nouvelles images
2. Dans `index.html`, remplacez les URLs dans les balises `<img src="...">`

### Ajouter un produit
Copiez-collez ce bloc dans la section `.products-grid` :
```html
<div class="product-card">
    <div class="product-image">
        <img src="URL_DE_VOTRE_IMAGE" alt="Description">
    </div>
    <div class="product-info">
        <h3>Nom du produit</h3>
        <p class="description">Description du produit</p>
        <p class="price">Prix€</p>
        <button class="btn-add">Ajouter au panier</button>
    </div>
</div>
```

## 📱 Responsive Design
Le site s'adapte automatiquement à tous les écrans :
- **Desktop** : 3 colonnes de produits
- **Tablette** : 2 colonnes de produits
- **Mobile** : 1 colonne de produits

## 💡 Concepts CSS utilisés

### Grid Layout
```css
.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}
```

### Flexbox
```css
header .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

### Transitions et animations
```css
.product-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}
```

## 🎓 Pour les étudiants débutants

### Ordre d'apprentissage recommandé
1. **Comprendre la structure HTML** (`index.html`)
   - Les balises de base
   - La sémantique HTML5
   
2. **Explorer le CSS** (`style.css`)
   - Les sélecteurs
   - Les propriétés de base
   - Le positionnement

3. **Expérimenter**
   - Changer les couleurs
   - Modifier les textes
   - Ajouter des produits
   - Personnaliser le design

### Exercices pratiques
- ✏️ Changer les couleurs du thème
- ✏️ Ajouter 3 nouveaux produits
- ✏️ Modifier les prix
- ✏️ Changer les images
- ✏️ Ajouter une section "À propos"
- ✏️ Personnaliser le footer

## 📚 Ressources utiles
- [MDN Web Docs](https://developer.mozilla.org/) - Documentation HTML/CSS
- [CSS-Tricks](https://css-tricks.com/) - Guides et astuces CSS
- [Unsplash](https://unsplash.com/) - Images gratuites
- [Google Fonts](https://fonts.google.com/) - Polices gratuites

## 👨‍💻 Améliorations possibles
- Ajouter JavaScript pour le panier
- Créer une page de détails produit
- Implémenter un système de filtres
- Ajouter une page "À propos"
- Créer un système de recherche

## 📄 Licence
Projet académique libre d'utilisation à des fins éducatives.

---

**Bon apprentissage ! 🚀**
