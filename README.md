# Vue d'ensemble
Une image se fait en deux passes : Klein compose la scène à partir de références fixes (décor, personnage, pose), puis Krea affine le rendu de peau et de lumière. Les références se créent une seule fois. Seules les étapes **C** à **F** se répètent pour chaque image.
1.  Décor de référence (Krea 2) : la pièce vide, toujours la même.
2.  Références du personnage (Krea 2) : une vue de face et une vue de 3/4 dos, sur fond gris.
3.  Pose : squelette dessiné dans l'éditeur OpenPose, directement sur le décor.
4.  Composition (FLUX.2 Klein 9B) : décor + personnage + squelette → la scène.
5.  Finition (Krea 2, denoise 0,3) : réalisme de la peau et de la lumière.
6.  Retouches et calques si besoin : main, reflet, séparation fond / ombres / personnage.
  
| Workflow | Rôle | Sortie (output/…) |
| --- | --- | --- |
| krea2-personnage-gguf.json | Décor et références du personnage | claudio/krea2_giulia_* |
| klein-scene-reference.json | Composition de la scène + calques | claudio/scene/ |
| krea2-affinage-gguf.json | Finition réaliste ou img2img | claudio/affinage/ |
| klein-retouche.json | Correction ciblée (main, reflet, rendu 3D → photo) | claudio/retouche/ |
| zimage-turbo-inpainting.json | Retouche par masque | claudio/ |

Serveur : Debian, RTX 3060 12 Go, conteneur tonino-8203-comfyui.  
Données : /mnt/md0/docker/claudio/data/comfyui/ (models/, custom_nodes/, input/, output/).  

# Installation (une seule fois)
Tout se télécharge dans `models/` avec l'**UID 1000** (utilisateur du conteneur).  
Prévoir environ **45 Go** libres.  
Après chaque ajout : touche R dans ComfyUI, ou redémarrage du conteneur pour une extension.  

```bash
M=/mnt/md0/docker/claudio/data/comfyui/models
N=/mnt/md0/docker/claudio/data/comfyui/custom_nodes
df -h /mnt/md0
```
  
Le modèle **GGUF** exige l'extension `GGUF` compatible **Krea 2** (elle remplace celle de city96 et garde Flux fonctionnel) :  
```bash
sudo mkdir -p /mnt/md0/docker/claudio/data/comfyui/_custom_nodes_backup
sudo mv "$N/ComfyUI-GGUF" /mnt/md0/docker/claudio/data/comfyui/_custom_nodes_backup/ComfyUI-GGUF-city96
sudo -u '#1000' git clone https://github.com/RealRebelAI/ComfyUI-GGUF_KREA-2 "$N/ComfyUI-GGUF"
```
  
## FLUX.2 Klein 9B (composition et retouches)
<ins>Le modèle est sur un dépôt protégé :</ins> accepter la licence sur la page **Hugging Face** `black-forest-labs/FLUX.2-klein-9b-fp8`, puis créer un jeton de lecture.
```bash
echo Entrer le jeton de lecture. Le jeton n'est pas enregistré.
read -rs HF_TOKEN
sudo -u '#1000' curl -fL -C - -H "Authorization: Bearer $HF_TOKEN" -o "$M/diffusion_models/flux-2-klein-9b-fp8.safetensors" \
  "https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-fp8/resolve/main/flux-2-klein-9b-fp8.safetensors"
sudo -u '#1000' curl -fL -C - -o "$M/text_encoders/qwen_3_8b_fp8mixed.safetensors" \
  "https://huggingface.co/Comfy-Org/flux2-klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors"
sudo -u '#1000' curl -fL -C - -o "$M/vae/flux2-vae.safetensors" \
  "https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors"
```
  
## [LoRA](./informations#lora)
| Fichier | Modèle | Force | Source |
| --- | --- | --- | --- |
| krea2_bre4st_implants_v3.safetensors | Krea 2 | 0,2 | Tensor.art / Civitai- |
| busty_bodyshape_flux2_klein_9b_v1.0.safetensors | Klein 9B | 0,8 (0,6–0,9) | Civitai, version 3283262- |

```bash
L=$M/loras
read -rs CIVITAI_TOKEN
sudo -u '#1000' sh -c "cd '$L' && curl -fLJO -H 'Authorization: Bearer $CIVITAI_TOKEN' 'https://civitai.com/api/download/models/3283262'"
```
  
Un LoRA ne fonctionne qu'avec le modèle pour lequel il a été entraîné.
  
## Détourage, pose et nœud maison
```bash
sudo -u '#1000' mkdir -p "$M/background_removal"
sudo -u '#1000' curl -fL -o "$M/background_removal/birefnet.safetensors" \
  "https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors"
sudo -u '#1000' git clone https://github.com/westNeighbor/ComfyUI-ultimate-openpose-editor "$N/ComfyUI-ultimate-openpose-editor"
sudo install -o 1000 -g 1000 -m 644 /tmp/claudio_nodes.py "$N/"   # nœud « Calque d'ombres (Claudio) », copié depuis le dépôt git
sudo docker restart tonino-8203-comfyui
```
  
<ins>Ne pas renommer le dossier de l'éditeur OpenPose :</ins> il ne s'ouvre plus sinon.  
Les dépendances des extensions s'installent automatiquement au démarrage ([entrypoint] Dépendances : … dans les journaux).
  
# Étape A – Décor de référence (Krea 2)
Le décor se génère une fois, vide, puis sert d'image 1 à toutes les scènes. 
**Workflow :** `krea2-personnage-gguf.json`
1.  Coller le prompt du décor dans le **bloc 1"" et vider le ""bloc 2"".
2.  Désactiver le **LoRA Bre4st** (sélection du nœud, Ctrl+B).
3.  Taille `768×1152`, **seed** en `randomize`.
4.  Générer jusqu'à obtenir une pièce avec un espace dégagé là où le personnage se tiendra.
5.  Garder le fichier : c'est l'**image 1** (DÉCOR).
  
```txt
A photograph of an empty, elegant bathroom, nobody in the scene.
Walls with classic wainscoting panels painted in deep sage olive green.
On the right, a freestanding green wooden vanity with a white marble top and an undermount white sink with brushed brass faucet, a lower open shelf holding neatly folded cream towels and a woven wicker basket.
Above the vanity, a large mirror with a thin brass frame and a lit brass wall sconce with a warm glowing shade.
On the marble top, a lit candle, a small glass jar and a ceramic soap dispenser. On the left, a white freestanding clawless bathtub near a tall window with soft daylight, a small vase of white flowers on the windowsill, a beige linen towel hanging on a wall hook.
Warm honey-toned wooden floor with a cream Berber rug with a subtle diamond pattern in the center of the room, leaving open floor space in front of the vanity.
Warm golden evening light, cozy and luxurious atmosphere, shot at eye level with a 35mm lens, vertical framing, realistic textures, interior design photography.
```
  
Exemple : [DÉCOR](./images/krea2_giulia_x2_00001_.png)
  
> [!NOTE]
> **Règles pour un bon décor :** toujours écrire **empty, nobody in the scene"", décrire l'emplacement de chaque meuble (gauche, droite, centre) et garder un sol dégagé devant l'élément avec lequel le personnage interagira.
  
# Étape B – Références du personnage (Krea 2)
Deux images du même personnage, sur le même fond gris et sous la même lumière, donnent à Klein son visage et sa silhouette sous deux angles.  
**Workflow :** `krea2-personnage-gguf.json`
1. Coller le prompt du décor dans le **bloc 1"" et dans le ""bloc 2"".
2. LoRA Bre4st réactivé à `0,2`.
3. Taille `768×1344` (les pieds tiennent dans le cadre), **seed** en `randomize`.

#### Bloc 1 – PERSONNAGE (identique pour les deux vues et toutes les images)
```txt
A photograph of a 25 year old American girl with an hourglass figure and very large DDD cup breasts.
She has long curly red hair cascading down her back and shoulders, smooth fair skin, a delicate symmetrical face with pinkish blush on her cheeks, dark eyebrows and red lipstick.
```
  
#### Bloc 2 – vue de face → image 2
```txt
Full body shot from head to toe, she stands facing the camera in a relaxed neutral pose, arms slightly away from her body, hands open and relaxed, feet visible on the floor, soft natural smile, looking straight at the camera.
She is topless and wears a black lace string bikini brief and is barefoot.
Plain light grey seamless studio backdrop, even soft frontal lighting, no harsh shadows, sharp focus on the face, realistic skin texture, professional reference photograph.
```
  
Exemple : [IMAGE 2](./images/fond_00002_.png)

#### Bloc 2 – vue de 3/4 dos → image 3
```txt
Full body shot from head to toe, three-quarter rear view: she stands with her back three-quarters to the camera, her body turned to the left so that her silhouette is seen in profile, the full volume of her very large bust clearly visible from the side, looking back over her shoulder at the camera with a soft natural smile.
Arms relaxed along her body, hands open, feet visible on the floor, barefoot.
She is topless and wears a black lace string bikini brief and is barefoot.
Plain light grey seamless studio backdrop, even soft lighting, no harsh shadows, sharp focus on the face, realistic skin texture, professional reference photograph.
```
  
Exemple : [IMAGE 3](./images/fond_00003_.png)
  
> [!NOTE]
> **Critères de choix, sur 4 à 6 essais par vue :** visage net et identique entre les deux vues, mains et pieds sans défaut (Klein reprend les défauts de la référence), tenue unie sans motif (pour qu'elle ne déteigne pas sur la scène).
  
# Étape C – Définir la pose (éditeur de squelette)
Le squelette dessiné sur le décor fixe à la fois la pose, la position et la taille du personnage.  
Il se trouve dans le groupe orange **GUIDE DE POSE** de `klein-scene-reference.json`.
  
1.  Clic droit sur le nœud **SQUELETTE → Open in Openpose Editor**.
2.  Background Image : charger le décor de l'étape **A**.
3.  Resize Canvas : même taille que le décor (par exemple 832×1248).
4.  Ajouter une personne et placer les points : tête, épaules, coudes, poignets, hanches, genoux, chevilles. Ajouter les points des mains si une main doit être posée précisément.
5.  Renvoyer la pose vers le nœud : elle s'enregistre dans le champ **POSE_JSON**. Fermer avec Échap.
6.  Vérifier l'**APERÇU DU GUIDE** (clic droit → Mettre en file d'attente les nœuds de sortie sélectionnés pour ne calculer que lui).

**Taille constante :** la hauteur tête–pieds du squelette fixe la taille du personnage.  
Sauvegarder le contenu de **POSE_JSON** d'une pose réussie dans un fichier texte, et partir de ce squelette pour les poses suivantes en ne déplaçant que les membres.  
  
> [!NOTE]
> **Partir d'une photo :** réactiver (Ctrl+B) les nœuds « (Optionnel) PHOTO » et « Extraire le squelette ».
> Le squelette de la photo arrive dans l'éditeur, il ne reste qu'à le corriger.
> Une pose faite dans DAZ Studio, rendue rapidement, fonctionne aussi.
  
> [!NOTE]
> **Sans guide :** sélectionner le groupe orange, Ctrl+B, et retirer de la consigne Klein la phrase qui mentionne l'image 4.
