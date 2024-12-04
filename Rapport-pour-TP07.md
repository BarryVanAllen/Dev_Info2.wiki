Théo

Cahuzac

2TL2

# Rapport pour la Partie spécifications.

La classe Fraction a été développée en respectant les spécifications fournies dans le code (**lien** : https://github.com/BarryVanAllen/Dev_Info2/blob/main/TP07%20%2B%20TP09).

Deux méthodes supplémentaire on été ajouté : 
* "_den_pas_negatif(self)_" qui s'assure que si un dénominateur est négatif, le "-" soit transfèrer eu 
numérateur. 

**Au final je n'ai pas implémenter "reduce(self)" car ce n'était pas vraiment demander dans les consignes et que ça pouvait amener à des erreurs. Donc je l'ai rétiré mais je peux réimplanter la fonction si nécessaire.**
* "_reduce(self)_" qui simplifie la fraction au maximum pour dans plusieurs cas évité d'avoir une réponse tel que 64/128 alors qu'on pourrais simplement afficher 1/2.

Je ai écrit certaines spécification comme "_RAISE : si den = 0 : renvoie une exception_" qu'une fois dans le constructeur car bien entendu l'erreur sera renvoyé dès l'initialisation de l'objet, alors il n'y a aucun intérêt à le précisé plusieurs fois.

**Lien** code test main : https://github.com/BarryVanAllen/Dev_Info2/blob/main/main

lien de la vidéo : https://www.youtube.com/watch?v=IjtfrNGyCfk&feature=youtu.be
=> Je n'ai pas été très en profondeur par manque de temps, la vidéo dépasse déjà le temps alloué je m'en excuse.