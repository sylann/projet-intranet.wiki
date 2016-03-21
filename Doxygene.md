Doxygen est une syntaxe pour commenter son code, elle se présente ainsi :

/**commentaire*/

Pour un commentaire sur plusieurs lignes :

/**
*commentaire
*suite
*fin
*/

Simple non?

Maintenant que vous savez comment commenter votre code avec la syntaxe Doxygen, voici de quoi agrémenter ces derniers, en effet, il existe ce que l'on appel des attributs, dont voici les principaux avec la façon de les déclarer :

/**commentaire \a X*/		ce commentaire indique que le paramètre X est dans cette 						fonction (afin de le faire ressortir dans la description)

/**blabla \author FlorianThug*/	içi, on dit que l'auteur de la fonction est FlorianThug

notez que blabla est facultatif (/** \author Monsieur*/ est tout à fait juste)


/**
* \brief Içi le résumé de la description...	une brève description de notre description
*...Qui peut prendre plusieurs lignes		(descripception)
*
*/


/** \bug ça marche pas là, il se passe ça*/		comme son nom l'indique, cet attribut est utilisé 							pour signaler des bugs dans la fonction


/** \date 1 juillet 1666*/			indique la date de création de la partie commentée


/** \fn Cette fonction fait ça*/		permet de décrire une fonction


/** Cette fonction fait ça avec \a X…	identifie les paramètres de la fonction commentée
* \param[out] nom_param commentaire		en sortie
* \param[in] nom_param2 commentaire2		en entrée
* \param nom_param_interne commentaire3	en interne
*/
/** Cette fonction fait ça avec \a X…
* \param[out] nom_param commentaire
* \param[in] nom_param2 commentaire2
* \param nom_param_interne commentaire3
* \return nom_param_retourné		le paramètre renvoyé par la fonction (on l'a ajouté au */						code d'avant)


/**
* \todo faire ça et ça				la liste des choses qu'il reste à faire
*/



Voilà, vous savez faire l'essentiel :) , je vous met un exemple de commentaire complet (donc, il vous faut tout ça à chaque fois -sauf qu'il n'y a pas forcément plusieurs paramètres- sinon fessée) pour que vous ayez une idée globale de l'utilité de cette syntaxe :

/**
* \author MonsieurBaguette
* \verificator MonsieurChiant
* \brief Calcule la distance entre deux points
* \param point1 Point 1 pour le calcul de distance.
* \param point2 Point 2 pour le calcul de distance.
* \return Un float représentant la distance calculée.
*/

Il vous est bien entendu imposé de commenter TOUTE vos fonctions.

C'est plutôt clair je trouve.
C'est tout pour moi !!
