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
  
# Chroma1-HD (références du personnage, négatif actif)
Chroma1-HD est un modèle texte-vers-image de 8,9 milliards de paramètres (base FLUX.1-schnell, licence Apache 2.0), non censuré et pris en charge nativement par ComfyUI.  
Il réutilise l'encodeur **T5-XXL** et le **VAE** de Flux : à télécharger que s'ils manquent. 
**Workflow :** `chroma-personnage.json` (26 étapes, CFG 3,5, euler / beta, shift 1, sortie claudio/chroma/).
```bash
ls "$M/text_encoders" "$M/clip" "$M/vae" 2>/dev/null | grep -iE "t5xxl|^ae"
sudo -u '#1000' curl -fL -C - -o "$M/diffusion_models/Chroma1-HD-fp8mixed.safetensors" \
  "https://huggingface.co/Comfy-Org/Chroma1-HD_repackaged/resolve/main/split_files/diffusion_models/Chroma1-HD-fp8mixed.safetensors"
# seulement s'ils manquent :
sudo -u '#1000' curl -fL -C - -o "$M/text_encoders/t5xxl_fp8_e4m3fn_scaled.safetensors" \
  "https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/t5xxl_fp8_e4m3fn_scaled.safetensors"
sudo -u '#1000' curl -fL -C - -o "$M/vae/ae.safetensors" \
  "https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/resolve/main/split_files/vae/ae.safetensors"
```
Aucune extension nécessaire : toucher **R** dans ComfyUI après le téléchargement.  
Le négatif de ce workflow est réellement appliqué (CFG 3,5) ; sa ligne sur l'âge (child, teen, young girl, underage, childlike face…) ne doit jamais être retirée.
  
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
Le décor se génère <ins>une fois</ins>, vide, puis sert d'image 1 à toutes les scènes.  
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
  
Exemple : [DÉCOR](./images/krea2_giulia_00001_.png)
  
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
  
Exemple : [IMAGE 2](./images/krea2_giulia_00002_.png)

#### Bloc 2 – vue de 3/4 dos → image 3
```txt
Full body shot from head to toe, three-quarter rear view: she stands with her back three-quarters to the camera, her body turned to the left so that her silhouette is seen in profile, the full volume of her very large bust clearly visible from the side, looking back over her shoulder at the camera with a soft natural smile.
Arms relaxed along her body, hands open, feet visible on the floor, barefoot.
She is topless and wears a black lace string bikini brief and is barefoot.
Plain light grey seamless studio backdrop, even soft lighting, no harsh shadows, sharp focus on the face, realistic skin texture, professional reference photograph.
```
  
Exemple : [IMAGE 3](./images/krea2_giulia_00003_.png)
  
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
  
# Étape D – Composer la scène (Klein)
Klein place le personnage dans le décor en respectant l'échelle, la lumière et les ombres. 
**Workflow :** `klein-scene-reference.json` (4 étapes, CFG 1, sortie à la taille du décor).
  
| Entrée | Contenu |
| --- | --- |
| Image 1 – DÉCOR | La pièce vide de l'étape A |
| Image 2 – PERSONNAGE | La vue de face de l'étape B |
| Image 3 – PROFIL | La vue de 3/4 dos de l'étape B |
| Image 4 – GUIDE | Le squelette de l'étape C, posé sur le décor |
| LoRA Busty Bodyshape | …v1.0.safetensors, 0,8 |
  
1.  Charger les trois images et vérifier le squelette.
2.  Adapter la **CONSIGNE** (encadré jaune) : tenue, pose, interaction avec le décor.
<inc>Exemple :</inc>  
```txt
Place the woman from image 2 into the bathroom from image 1.
She is a 25 year old girl: keep her face, long curly red hair, fair skin and makeup exactly as in image 2.
Image 3 shows the same girl from the side: keep her body proportions and hourglass silhouette exactly as seen in image 3.
She now wears red sexy lace lingerie.
Her pose, her position in the frame and her size exactly match the colored stick-figure skeleton drawn in image 4; the skeleton lines themselves must not appear in the result.
She stands in front of the green vanity, her left hand resting flat on the white marble top, fingers fully visible.
The mirror reflects only the opposite wall.
Match the warm lighting and the camera perspective of image 1.
Keep the bathroom exactly as in image 1.
```
3.  Exécuter plusieurs fois (seed en randomize) et garder l'image où la pose, l'échelle et les mains sont justes. Le rendu de peau se règle à l'étape E.
  
# Étape E – Finition réaliste (Krea)
Un passage léger dans Krea garde la composition de Klein et refait la peau, la lumière et les textures.  
**Workflow :** `krea2-affinage-gguf.json`.
  
1.  Charger l'image de l'étape **D** dans **IMAGE DE DÉPART**.
2.  Bloc **PERSONNAGE** inchangé ; bloc **SCÈNE** = ce que montre l'image (décor, tenue).
3.  Denoise 0,3, seed en randomize, LoRA Bre4st à 0,2.
4.  Comparer Résultat et l'aperçu de l'image de départ.

| Denoise | Effet |
| --- | --- |
| 0,25 | Corrections minimes, visage et pose intacts |
| 0,30 | Réglage par défaut : peau et lumière de Krea |
| 0,35 | Rendu plus marqué, légère dérive possible |
| 0,60–0,75 | Réinterprétation : partir d'un décor vide et laisser Krea dessiner le personnage |
  
> [!NOTE]
> Plus le denoise monte, plus Krea invente, et plus les mains et les pieds peuvent dériver.
  
# Étape F – Retouches ciblées et calques
Une image presque parfaite se corrige défaut par défaut avec `klein-retouche.json`.  
Charger l'image dans **IMAGE À CORRIGER**, écrire la correction et ce qui ne doit pas changer, exécuter. Un seul défaut par passe.

**Main :**
```txt
Fix her left hand so it looks natural and anatomically correct, with five fingers resting flat on the marble top.
Keep everything else in the image exactly unchanged: same woman, face, hair, body, lingerie, pose, bathroom, lighting and framing.
```
  
**Retirer le personnage du reflet en gardant le reste du reflet**
```txt
In the mirror, remove only the reflection of the woman.
Keep the rest of the reflection exactly as it is: the reflected walls, window, light, towel and every object stay unchanged.
Fill the area where her reflection was with the continuation of the reflected bathroom behind her: the green wall panels and whatever is naturally behind her in the reflected room, with matching perspective and lighting.
Keep everything outside the mirror exactly unchanged: same woman in the foreground, face, hair, body, lingerie, pose, vanity, bathroom, lighting and framing.
```
  
**Par masque :** `zimage-turbo-inpainting.json`, masque peint sur la zone seule (clic droit sur l'image → éditeur de masque), denoise 0,6–0,7.  
Après une retouche Klein, un passage dans krea2-affinage à 0,25–0,3 redonne le rendu de peau de Krea.
  
# Calques
Le groupe « Calques » de `klein-scene-reference.json` produit trois fichiers dans **output/claudio/scene/**, à superposer dans cet ordre dans Photoshop, Photopea ou GIMP :
1.  **fond** - le décor de référence.
2.  **ombres** - PNG noir transparent, l'opacité porte l'ombre (nœud « Calque d'ombres (Claudio) » : seuil 0,06, flou 4, intensite 1,0).
3.  **personnage** - détouré par BiRefNet.
  
> [!NOTE]
> Si le calque d'ombres assombrit tout le décor, il faut monter seuil à 0,10–0,15.

# Annexe – Rendu 3D en photo réaliste
Un rendu 3D (DAZ Studio ou autre) devient une photo en **deux passes** : `Klein` change le rendu en gardant tout le reste, puis `Krea` ajoute son réalisme.
1.  `klein-retouche.json` : charger le rendu 3D dans **IMAGE À CORRIGER** (une petite image est agrandie automatiquement à environ 1 MP).
**Consigne :**
```txt
Transform this 3D render into a realistic photograph of a real adult woman in her late twenties.
Keep exactly the same person, face shape, hairstyle and hair colour, body proportions, pose, clothing, suitcase, room, camera angle and framing.
Replace the CGI look with real photographic detail: natural skin texture with pores, realistic hair strands, real fabric with natural folds, realistic wooden floor and walls, natural indoor lighting with soft shadows, shot on a 35mm lens, high-end photography.
```
2.  Exécuter plusieurs fois et garder l'image la plus fidèle à l'original.
3.  `krea2-affinage-gguf.json`, denoise 0,3 : bloc *PERSONNAGE** décrivant la personne du rendu, bloc **SCÈNE** décrivant la pièce.
  
Alternative en une seule passe : `krea2-affinage` avec le rendu 3D en image de départ et un denoise de 0,5–0,6 ; plus réaliste, mais moins fidèle au visage et à la pose.  
Les proportions très exagérées d'un rendu 3D sont souvent « corrigées » vers le réalisme par les deux modèles : pour les conserver, les décrire explicitement dans la consigne et, avec Klein, activer le LoRA Busty Bodyshape.
  
# Dépannage et règles
| Symptôme | Cause | Solution |
| --- | --- | --- |
| Exécuter ne produit rien de nouveau | Seed en fixed : ComfyUI réutilise le résultat en cache | Passer le seed en randomize ou changer sa valeur |
| Nœud rouge, modèle introuvable | Fichier ajouté pendant que ComfyUI tourne, ou nom différent | Touche R, puis resélectionner le fichier dans le nœud |
| Pieds déformés, jambes en trop | Plan pied trop petit, reflet dans le miroir | Cadrer tête–genoux, miroir sans reflet, générer plus grand |
| Personnage de taille variable | Taille laissée au modèle | Guide de pose (étape C) avec le même squelette |
| Silhouette « adoucie » | Une seule vue de référence | Image 3 de profil + LoRA Busty Bodyshape |
| Tenue de la référence recopiée | Motif ou couleur trop présents dans l'image 2 ou 3 | Références en tenue unie, nommer la nouvelle tenue dans la consigne |
| docker logs -f semble bloqué | La commande suit les journaux en continu | Ctrl+C, puis sudo docker logs --tail 5 tonino-8203-comfyui |
| Erreur Impact Pack KeyError: 'default' | Fichier impact-pack.ini vide | Sans conséquence ; renommer le fichier pour la faire disparaître |
| Génération très lente | Gemma occupe la carte | nvidia-smi, puis décharger le modèle Ollama |
  
**Commande MAC** - Dans le terminal `ssh -N -L 8188:127.0.0.1:8203 tonino@192.168.1.6`, entrer le mot de passe, puis ouvrir l'URL `http://localhost:8188`  
**Commande PC** - Dans PowerShell `ssh -N -L 8188:172.18.0.203:8188 tonino@192.168.1.6`, entrer le mot de passe, puis ouvrir l'URL `http://localhost:8188`  
  
## Règles du projet
- ComfyUI n'a pas d'authentification : pas d'exposition publique via NPM sans liste d'accès ou VPN.
- Nettoyage Docker : uniquement docker image prune -f et docker builder prune -f ; jamais --remove-orphans, system prune, -a ni --volumes.
- Vider les dossiers d'images : input/ (onglet Importés) et output/ (onglet Générés) sur le serveur, en gardant les références.
  
# Nettoyage
1. Voir ce qui va être supprimé
```bash
C=/mnt/md0/docker/claudio/data/comfyui
sudo du -sh "$C/output" "$C/input" "$C/temp" 2>/dev/null
sudo find "$C/input" -type f ! -name 'ref_*' | head -50
```
  
2. Vider les images générées (onglet « Générés »)
```bash
sudo find "$C/output" -mindepth 1 -delete
```
  
3. Vider les images importées et les masques (onglet « Importés »), sauf les ref_*
```bash
sudo rm -rf "$C/input/clipspace"
sudo find "$C/input" -type f ! -name 'ref_*' -delete
sudo find "$C/input" -mindepth 1 -type d -empty -delete
```
  
4. Vider les fichiers temporaires (aperçus)
```bash
sudo find "$C/temp" -mindepth 1 -delete 2>/dev/null
```
  
5. Vider l'historique et la file d'attente de ComfyUI
ComfyUI n'est pas publié sur l'hôte, donc on l'appelle par son IP Docker :
```bash
curl -s -X POST http://172.18.0.203:8188/history -H 'Content-Type: application/json' -d '{"clear":true}'
curl -s -X POST http://172.18.0.203:8188/queue   -H 'Content-Type: application/json' -d '{"clear":true}'
```
  
Recharger ensuite la page ComfyUI (F5). Les onglets **Générés** et **Importés** sont vides, sauf tes références.
