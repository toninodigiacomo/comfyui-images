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


