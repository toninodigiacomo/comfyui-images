# LoRA
LoRA veut dire Low-Rank Adaptation, « adaptation de rang faible » en français. C'est une petite extension qu'on branche sur un gros modèle pour lui apprendre une chose précise, sans le réentraîner en entier.
  
Le principe. Un modèle comme Krea 2 ou Klein contient des milliards de réglages internes, appelés « poids ».  
Le réentraîner entièrement pour lui apprendre un style ou une silhouette coûterait énormément de calcul et produirait un nouveau fichier de plus de 10 Go.  
Un LoRA n'apprend qu'une petite correction, qu'il ajoute par-dessus ces poids. 
« Rang faible » renvoie à l'astuce mathématique qui permet de stocker cette correction dans très peu de place : deux petites matrices au lieu d'une énorme. 
  
#### Concrètement dans tes workflows
- Le nœud **LoraLoaderModelOnly** se place entre le chargeur de modèle et la génération : il « modifie » le modèle à la volée, sans toucher au fichier d'origine.
- La force (0,2, 0,8…) règle combien de cette correction est appliquée. À 0, le LoRA n'a aucun effet. À 1, il s'applique pleinement. Au-delà, on exagère, et les déformations apparaissent souvent.
- On peut en empiler plusieurs, comme dans le workflow Krea avec le LoRA réalisme et Bre4st à la suite. Leurs effets s'additionnent.
- Un LoRA ne marche qu'avec le modèle pour lequel il a été entraîné. C'est pour ça que Bre4st (Krea 2) et Busty Bodyshape (Klein 9B) ne sont pas interchangeables.
  
#### À quoi ça sert en général
Un style (aquarelle, photo argentique), un détail anatomique ou une silhouette, un objet, ou un personnage précis.  
En entraînant un LoRA sur 20 à 30 images s'un personnage, on obtiendra un visage identique dans toutes les générations, sans images de référence.

## LoKr (LoRA Bre4st)
C'est une variante de la même idée, avec une autre astuce mathématique pour compresser la correction.  
Dans **ComfyUI**, ça s'utilise exactement de la même façon.
  
