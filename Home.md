# Commençons pas une présentation

Qu'est-ce que Stolp of Varinye ? 

Il s'agit là de l'ébauche d'un projet réaliser en collaboration avec 2 amis pour validé notre années de L2. Bien que celui-ci ne fut pas finis et que l'implémentation de de la compatibilité Android n'ai jamais été pleinement réalisé, il possède néanmoins certaines fonctionnalité techniques intéressante.

Pour résumer l'objectif de départ, l'idée était de réaliser un jeu mobile inspiré de l'oeuvre des **"Escalier de Penrose"** réalisé par M. Escher. Il en vas sans dire que la première difficulté fus de revisité ce concept dans une idée qui n'avais pas encore été exploré : celle de la répétition de manière instancier des escaliers. 

Pour expliquer plus clairement, l'objectif du jeu était de proposer un jeu d'énigme dans un monde formé d'instance du même terrain, tout ce qui arrivait à un terrain, arrivant aux autres instances. 

***

# Travail de programmation

Ce projet fut pour moi un nouveau défis, en parti par l'utilisation de Shader ainsi que des scriptables objects. Travail que je vais détailler plus en détail ci-dessous : 

## Shader et Stencil Buffer

L'utilisation de Stencil Buffer et plus particulièrement des Stencil Buffer fut très pratique dans le cadre de ce projet. En effet, j'avais pour objectif de créer une "loupe" qui permettait en regardant au travers de voir des objet invisible le reste du temps. Pour faire simple, des rayons sont émis par un objet "master" qui vont rebondir sur les objets marqués "client". Ce rebond permet alors de renvoyer l'image de l'objet et par conséquent de le voir à travers le "master qui lui est équipé d'un material transparent. L'effet final peut donc ressembler à celui ci-dessous : 

![shaderDemo](https://i.ibb.co/gjTgPJ0/shader-Demo.gif)
![Pres Nina Yuri Portefolio](https://user-images.githubusercontent.com/114059469/191930265-32b12a1c-e7ff-4f4b-8aab-13ac1c99aadc.png)