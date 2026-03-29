# Boutique Diayma

## 1. Nom du projet et description
Boutique Diayma est une application ASP.NET Core 2.0 qui illustre un magasin en ligne simple avec gestion du catalogue, du panier, des commandes et de la localisation.

## 2. Quels sont les projets de la solution ?
- `P2FixAnAppDotNetCode/Diayma.csproj`

## 3. Quelle est la version SDK .NET utilisée par ces projets ?
- Framework cible : `netcoreapp2.0`
- SDK spécifié dans `global.json` : `2.1.202`

## 4. Installer le SDK
- Installation nécessaire : .NET Core SDK `2.1.202`
- Le fichier `global.json` du dépôt indique la version requise :
  ```json
  {"sdk": {"version": "2.1.202"}}
  ```

## 5. Créer votre propre dépôt GitHub personnel
- Le projet est déjà initialisé en Git local dans ce dossier.
- Le remote actuel est l’origin d’origine : `https://github.com/devehod/BoutiqueDiayma2025.git`
- Pour lier votre propre dépôt personnel, créez-le sur GitHub puis utilisez :
  ```bash
  git remote remove origin
  git remote add origin https://github.com/<VOTRE_UTILISATEUR>/<VOTRE_REPO>.git
  git push -u origin master
  ```

## 6. Explorez l’application. Signalez 2 bugs trouvés
1. `P2FixAnAppDotNetCode/Models/Repositories/ProductRepository.cs` — ligne 15
   - Le champ `static List<Product> _products` est recréé dans le constructeur à chaque nouvelle instance. Avec `ProductRepository` enregistré en `Transient`, l’inventaire est réinitialisé à chaque requête et les stocks ne sont pas conservés.
2. `P2FixAnAppDotNetCode/Components/CartSummaryViewComponent.cs` — ligne 12
   - Le constructeur fait `cart as Cart` sans vérification. Si l’injection DI fournit un `ICart` non convertible en `Cart`, `_cart` devient `null`, ce qui casse le rendu de la vue.

## 7. Points d’arrêt
| Fichier | Ligne | Description |
|---|---|---|
| `Components/CartSummaryViewComponent.cs` | 12 | Construction du composant de résumé du panier |
| `Controllers/ProductController.cs` | 15 | Assignation de `_productService` et `_languageService` |
| `Controllers/OrderController.cs` | 17 | Assignation de `_cart`, `_orderService` et `_localizer` |
| `Controllers/CartController.cs` | 15 | Assignation de `_cart` et `_productService` |
| `Startup.cs` | 20 | Initialisation de la configuration `Configuration`

## 8. Namespaces, classes et méthodes visités avant l’affichage des produits sur l’écran d’accueil
1. `P2FixAnAppDotNetCode.Program.Main()` — Pas à pas principal (F10)
2. `P2FixAnAppDotNetCode.Program.CreateWebHostBuilder()` — Pas à pas détaillé (F11)
3. `P2FixAnAppDotNetCode.Startup.ConfigureServices(IServiceCollection)` — Pas à pas détaillé (F11)
4. `P2FixAnAppDotNetCode.Startup.Configure(IApplicationBuilder, IHostingEnvironment)` — Pas à pas détaillé (F11)
5. `P2FixAnAppDotNetCode.Controllers.ProductController.Index()` — Pas à pas détaillé (F11)
6. `P2FixAnAppDotNetCode.Models.Services.ProductService.GetAllProducts()` — Pas à pas détaillé (F11)
7. `P2FixAnAppDotNetCode.Models.Repositories.ProductRepository.GetAllProducts()` — Pas à pas détaillé (F11)
8. `P2FixAnAppDotNetCode.Components.CartSummaryViewComponent.Invoke()` — Pas à pas principal (F10)
9. `P2FixAnAppDotNetCode.Components.LanguageSelectorViewComponent.Invoke()` — Pas à pas principal (F10)

> Ces étapes montrent le pipeline de démarrage, l’initialisation des services, puis le contrôleur et le repository qui fournissent les produits à la vue.

## 9. Déployer la solution sous forme d’exécutable Windows
Commande utilisée :
```bash
dotnet publish -c Release -r win-x64 --self-contained true
```

## 10. Lien drive pour l’exécutable
- Dossier publié : `P2FixAnAppDotNetCode/bin/Release/netcoreapp2.0/win-x64/publish/`
- Exécutable : `Diayma.exe`
- Lien vers l’exécutable : `À compléter`

## 11. Optionnel
- a) Ajout de la langue Wolof : `wo` ajouté aux cultures supportées et aux ressources de langue.
- b) Commits effectués localement :
  1. `Add README answers and task summary`
  2. `Add VS Code launch and tasks configuration`
  3. `Add Wolof localization support and supported cultures`
- c) Déposer le lien GitHub sur Google Classroom : `À compléter`

## Notes techniques
- Le projet principal de la solution est `P2FixAnAppDotNetCode/Diayma.csproj`.
- Le SDK requis est `2.1.202` pour `netcoreapp2.0`.
- Les fichiers de débogage VS Code sont dans `.vscode/launch.json` et `.vscode/tasks.json`.
- Le dépôt Git local contient des modifications prêtes à être commitées et poussées.
