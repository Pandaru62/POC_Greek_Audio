# Audio Vocabulary Learning — POC

## Présentation

Ce projet est une preuve de concept (POC) d'une application d'apprentissage de vocabulaire basée sur l'écoute et la répétition.

L'objectif est de générer automatiquement des sessions audio permettant d'apprendre une langue étrangère au quotidien, notamment lors de déplacements, sans interaction avec un écran.

Le POC utilise actuellement le français comme langue source et le grec moderne comme langue cible.

## Fonctionnalités

- Génération de prononciations grâce à Edge TTS.
- Mise en cache des fichiers audio pour éviter les générations redondantes.
- Personnalisation du débit de prononciation.
- Apprentissage de vocabulaire organisé par thèmes.
- Répétition et mémorisation active.
- Assemblage automatique d'une session au format MP3.

## Technologies

- Python
- Edge TTS
- Pydub
- FFmpeg

## Installation

### Prérequis

- Python 3.12 ou 3.13
- FFmpeg accessible depuis le PATH

Sous Windows, FFmpeg peut être installé avec :

```bash
winget install Gyan.FFmpeg
```

### Environnement virtuel

Créer un environnement virtuel :

```bash
python -m venv .venv
```

Activer l'environnement sous Windows :

```bash
.venv\Scripts\activate
```

Sous Linux ou macOS :

```bash
source .venv/bin/activate
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

## Génération d'une session audio

Le vocabulaire est défini dans le fichier `vocabulaire.json` :

```json
[
  {
    "theme": "Restaurant",
    "fr": "L'addition",
    "el": "Ο λογαριασμός"
  }
]
```

Pour générer une session :

```bash
python session.py
```

Le fichier `session_grec.mp3` est généré à la racine du projet. Les prononciations individuelles sont conservées dans le dossier `cache/`.

## Configuration

Les paramètres de génération sont modifiables dans le fichier `session.py` :

```python
VOICES = {
    "fr": "fr-FR-DeniseNeural",
    "el": "el-GR-NestorasNeural"
}

DURATION = 10 * 60 * 1000
PAUSE = 4000
REPETITIONS = 2
```

Les durées sont exprimées en millisecondes.

### Changer de langue

Lister les voix disponibles :

```bash
edge-tts --list-voices
```

Tester une voix :

```bash
edge-tts --voice en-GB-RyanNeural --text "Hello" --write-media test.mp3
```

Tester une prononciation avec un débit réduit :

```bash
edge-tts --voice el-GR-NestorasNeural --rate=-30% --text "Ο λογαριασμός" --write-media test.mp3
```

Pour utiliser une autre langue cible, adapter le dictionnaire `VOICES`, le fichier JSON et les références aux codes de langue dans `session.py`.

## Perspectives d'évolution

- Stockage du vocabulaire dans une base de données.
- Bibliothèque audio permanente.
- Diversification des activités pédagogiques.
- Mise en contexte du vocabulaire.
- Suivi de la progression.
- Répétition espacée.
- Génération de sessions personnalisées.
- Interface web et mobile.

## Limitations

Ce projet est expérimental. Edge TTS nécessite une connexion Internet lors de la génération des prononciations et repose sur un service distant dont la disponibilité n'est pas garantie.