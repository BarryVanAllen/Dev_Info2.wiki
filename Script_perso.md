Fonctionnalités du programme

Le programme que nous avons développé est un système de gestion de stock automatisé qui permet à un utilisateur de gérer efficacement les données de produits stockés dans des fichiers CSV. Les fonctionnalités clés du programme incluent :

    Consolidation des données CSV : Le programme est capable de lire plusieurs fichiers CSV depuis un répertoire spécifié, puis de consolider les données dans un seul DataFrame. Cette consolidation permet une gestion simplifiée des informations relatives aux stocks (quantité, prix, catégorie, etc.).

    Recherche dans les stocks : L'utilisateur peut effectuer des recherches par différents critères tels que le nom du produit, la quantité ou le prix unitaire. Cette fonctionnalité facilite la gestion des stocks en permettant une recherche rapide et ciblée.

    Génération de rapports : Le programme permet de générer des rapports détaillés sous forme de fichiers Excel ou CSV. Ces rapports incluent un récapitulatif global des stocks ainsi que des rapports par catégorie de produits. Ils sont automatiquement sauvegardés dans un fichier spécifié par l'utilisateur.

    Interface en ligne de commande : Le programme fonctionne principalement via la ligne de commande, offrant des options telles que la recherche d'un produit spécifique ou la génération d'un rapport global ou par catégorie. L'utilisateur peut entrer des paramètres de recherche ou de génération de rapports directement depuis la ligne de commande.

Rapport sur l’utilisation des outils d’IA

Dans le cadre de ce projet, j’ai utilisé plusieurs outils d’intelligence artificielle pour m'aider dans le développement et la gestion des tâches complexes. Parmi ces outils, ChatGPT et GitHub Copilot ont été les plus utilisés.
Outils Utilisés

    ChatGPT : J'ai utilisé ChatGPT principalement pour :
        Générer des idées de fonctionnalités : Lorsque le programme a pris forme, j'ai sollicité ChatGPT pour me fournir des suggestions d'amélioration, de nouvelles fonctionnalités ou de meilleures pratiques pour la gestion des erreurs.
        Réécriture de code : Parfois, le code que j’écrivais n’était pas optimal ou il me manquait des éléments. ChatGPT m'a aidé à restructurer ou à optimiser des parties de mon code.
        Explications sur des erreurs : Lorsque je rencontrais des erreurs dans mon code, je pouvais expliquer le problème à ChatGPT, qui me fournissait des pistes pour résoudre ces erreurs.

Claude.ia m'a aussi aidé, je l'ai utilisé pour des question plus technique car j'ai l'impression qu'il est plus complet dans ses rédaction de programme que chatGPT, cependant il est assez capricieux avec quelques bug donc son implication est minime.


ChatGPT m'a aider a savoir comment séparer le programme en plusieurs fichiers, au départ je n'avais que un grand ramassie de code pas très lisible et avec des bugs. mais avec les différents prompt tel que : 
Reprend ce programme et sépare le en plusieurs fichiers cohérent.

et parfois chatgpt était contre moi, ou il a ajouter a cette ligne de code 
df = pd.read_csv(filepath, **sep=';'**) ce qui est en gras. et ce petit ajout m'as fait perdre plusieurs grosse minutes ou je ne comprenais pas pourquoi mon programme ne fonctionnais plus.